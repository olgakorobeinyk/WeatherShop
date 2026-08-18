# Test Framework Improvement Suggestions

A working list of proposed improvements to the Weather Shopper Playwright suite,
covering architecture, test data, stability, environment configuration, and CI/CD.
Items marked **Implemented** are already in the codebase; the rest are open
proposals, roughly grouped by theme.

## Architecture & Design Patterns

### 1. Facade fixture for pages, dedicated fixtures for test data

Keep a single `app` fixture as a facade over all page objects (cheap to construct,
keeps spec signatures short), but pull anything that varies per test — fake
identities, payment data — into their own composable fixtures instead of building
them inline in the spec body.

**Before** — the spec built its own test data inline, and a missing `.env` var
silently became an empty string instead of failing clearly:

```ts
test(`...`, async ({ app, weatherShop }) => {
  const fakePerson = getFakeUser('en')
  // ...
  await app.payments.fillCreditCardForm(
    fakePerson.email,
    process.env.CARD_NUMBER || '',
    process.env.EXPIRATION_DATE || '',
    process.env.CVV || ''
  )
})
```

**After** — `test-options.ts` exposes `app`, `fakePerson`, and `card` as
fixtures. `fakePerson` was already generated (via `@faker-js/faker`); `card`
should be too, rather than sourced from `.env` — see #5 for why Stripe's
test-mode card numbers don't need configuring in the first place:

```ts
// test-options.ts
// Stripe test-mode cards are public, documented values, not secrets:
// https://docs.stripe.com/testing#cards
const STRIPE_TEST_CARDS = {
  success: '4242424242424242',
  decline: '4000000000000002',
} as const

function futureExpiry(yearsAhead = 5): string {
  const now = new Date()
  const month = String(now.getMonth() + 1).padStart(2, '0')
  const year = String((now.getFullYear() + yearsAhead) % 100).padStart(2, '0')
  return `${month}/${year}`
}

export type TestOptions = {
  weatherShop: string,
  app: Pages,
  fakePerson: ReturnType<typeof getFakeUser>,
  card: Card,
}

export const test = base.extend<TestOptions>({
  weatherShop: ['', { option: true }],

  app: async ({ page }, use) => {
    await use(new Pages(page))
  },

  fakePerson: async ({}, use) => {
    await use(getFakeUser('en'))
  },

  card: async ({}, use) => {
    await use({
      number: STRIPE_TEST_CARDS.success,
      exp: futureExpiry(),
      cvv: '123',
    })
  },
})
```

The spec just declares what it needs, with no `.env` dependency for payment
data at all:

```ts
test(`...`, async ({ app, weatherShop, fakePerson, card }) => {
  // ...
  await app.payments.fillCreditCardForm(fakePerson.email, card.number, card.exp, card.cvv)
})
```

### 2. Component-based Page Object Model

Introduce a small class hierarchy so pages and reusable UI fragments (header,
cart badge, nav) share a common base instead of every page object re-declaring
the same locators. A generic `BaseComponent` wraps either a `Page` or a
`Locator` as its root, `BasePage` specializes it for full pages, and concrete
components/pages extend from there:

```ts
import { Page, Locator } from "@playwright/test"

export interface Locatable {
  locator(selector: string): Locator
  getByRole: Page['getByRole']
  getByText: Page['getByText']
  getByTestId: Page['getByTestId']
}

export abstract class BaseComponent<T extends Locatable> {
  constructor(protected readonly root: T) {}
}

export interface Navigatable {
  open(url: string): Promise<void>
}

export abstract class BasePage extends BaseComponent<Page> implements Navigatable {
  async open(url: string) {
    await this.root.goto(url)
  }
}

// Reusable component, usable on any page that renders it
export class Header extends BaseComponent<Locator> {
  private cartCount = this.root.locator('#cart')

  async getCartCount() {
    return this.cartCount.textContent()
  }
}

// Concrete page, composed of components rather than one flat class
export class ProductListingPage extends BasePage {
  private header = new Header(this.root.locator('header'))
}
```

This also gives shared fragments like the cart badge (currently duplicated as
`#cart` inside [POM/ProductListting.ts](../POM/ProductListting.ts)) a proper
home instead of living inside whichever page object happened to need it first.

### 3. Extract test-step logic into per-functionality `steps` fixtures

Business flows (set temperature, add product to cart, pay, verify) are
currently written as inline `test.step()` blocks inside the spec loop. Moving
them out keeps the spec readable as a sequence of named actions and keeps
step-wrapping/reporting logic in one place — but a single flat `steps` object
covering every flow would grow into its own god object as the suite adds
scenarios. Split it by functionality instead, mirroring the same domain
boundaries the page objects already use: `createProductSteps` wraps
`MainPage`/`ProductsListing` (browsing, category selection, adding to cart),
`createCheckoutSteps` wraps `CheckoutPage`/`Payments`/`ThankYouPage`
(paying, confirming the order). Each stays small and focused, and a new
domain (e.g. account management, if the suite grows there) gets its own
`createXSteps` module instead of bloating an existing one.

Expose each as its own fixture rather than a value built inside the test —
that's the more consistent design, since it puts them on the same footing as
`app`, `card`, and `fakePerson`: the spec never manually constructs them, it
just declares what it needs and Playwright resolves and memoizes each fixture
per test.

```ts
// steps/createProductSteps.ts
//
// Import `test`/`expect` from "@playwright/test" here, not the extended
// `test` from test-options.ts. test-options.ts imports this file to wire the
// `productSteps` fixture, so importing the extended `test` back here would
// create a circular import. test.step() attaches to whichever test is
// currently running regardless of which `test` instance it's called through,
// so the base import works identically.
import { test, expect } from "@playwright/test"
import { Pages } from "@POM/Pages"
import { ProductCategory, PriceLevel } from "@interfaces/CosmeticStore"

export function createProductSteps(app: Pages, weatherShop: string) {
  return {
    setTemperature: (temperature: number) =>
      test.step(`Set temperature to ${temperature}°C`, () =>
        app.mainPage.setupTemperatureRoute(temperature)),

    openStoreAndSelectCategory: (category: ProductCategory, temperature: number) =>
      test.step(`Open store, switch to ${category}`, async () => {
        await app.mainPage.open(weatherShop)
        await expect(app.mainPage.getCurrentTemperature())
          .toHaveText(new RegExp(`^${temperature}`))
        await app.mainPage.buyProduct(category)
      }),

    addProduct: (name: string, price: PriceLevel, expectedCount: number) =>
      test.step(`Add ${name} (${price}) to cart`, async () => {
        await app.productListing.addProductToCard(name, price)
        await app.productListing.waitForProductTobeAdded(expectedCount)
      }),

    openBasket: () =>
      test.step('Open shopping basket', () => app.productListing.openShopingBusket()),
  }
}
```

```ts
// steps/createCheckoutSteps.ts
import { test, expect } from "@playwright/test"
import { Pages } from "@POM/Pages"
// Type-only import: erased at compile time, so it never touches the runtime
// module graph — safe even though test-options.ts imports this file back.
// A plain (non-`type`) import of a type-only export would risk breaking
// under Playwright's esbuild-based transform, which transpiles each file in
// isolation without full cross-file type info.
import type { Card } from "../test-options"

export function createCheckoutSteps(app: Pages) {
  return {
    verifyCartContents: (product1: string, product2: string) =>
      test.step('Verify cart contains both products', async () => {
        await expect(app.checkoutPage.getContentOfTable(product1), 'Product was not added to cart').toBeVisible()
        await expect.soft(app.checkoutPage.getContentOfTable(product2), 'Product was not added to cart').toBeVisible()
      }),

    payWithCard: (email: string, card: Card) =>
      test.step('Pay by credit card', async () => {
        await app.checkoutPage.buyViaCreditCard()
        const paymentResponse = await app.payments.fillCreditCardForm(email, card.number, card.exp, card.cvv)
        expect(app.payments.getPaymentStatus(paymentResponse), 'Payment was not successful').toBe(200)
        const sentData = app.payments.getPaymentRequestData(paymentResponse)
        expect(sentData.email, 'incorrect email in payload').toBe(email)
        expect(sentData.cardNumber.replace(/\s/g, ''), 'incorrect card number in payload').toBe(card.number.replace(/\s/g, ''))
        expect(sentData.cardCvc, 'incorrect cvc in payload').toBe(card.cvv)
      }),

    confirmOrderSuccess: () =>
      test.step('Check Thank you page', async () => {
        await expect(await app.thankYouPage.getTitleText()).toHaveText('PAYMENT SUCCESS')
      }),
  }
}
```

```ts
// test-options.ts
import { test as base } from "@playwright/test"
import { Pages } from "@POM/Pages"
import { getFakeUser } from "@utils/FakePerson"
import { createProductSteps } from "./steps/createProductSteps"
import { createCheckoutSteps } from "./steps/createCheckoutSteps"

export type TestOptions = {
  weatherShop: string
  app: Pages
  fakePerson: ReturnType<typeof getFakeUser>
  card: Card
  productSteps: ReturnType<typeof createProductSteps>
  checkoutSteps: ReturnType<typeof createCheckoutSteps>
}

export const test = base.extend<TestOptions>({
  weatherShop: ['', { option: true }],
  app: async ({ page }, use) => use(new Pages(page)),
  fakePerson: async ({}, use) => use(getFakeUser('en')),
  card: async ({}, use) => { /* see #5 below */ },

  productSteps: async ({ app, weatherShop }, use) => {
    await use(createProductSteps(app, weatherShop))
  },

  checkoutSteps: async ({ app }, use) => {
    await use(createCheckoutSteps(app))
  },
})
```

The spec then only declares what it needs, with no manual wiring:

```ts
test(`...`, async ({ productSteps, checkoutSteps, fakePerson, card }) => {
  await productSteps.setTemperature(temperature)
  await productSteps.openStoreAndSelectCategory(category, temperature)
  await productSteps.addProduct(product1, product1PriceLevel, 1)
  await productSteps.addProduct(product2, product2PriceLevel, 2)
  await productSteps.openBasket()

  await checkoutSteps.verifyCartContents(product1, product2)
  await checkoutSteps.payWithCard(fakePerson.email, card)
  await checkoutSteps.confirmOrderSuccess()
})
```

**Merging further**: `productSteps`/`checkoutSteps` can be collapsed into one
namespaced `steps` facade fixture later, the same way `Pages` stays a single
`app` fixture instead of one per page object (#1) — the domain split then
lives only at the module level (`createProductSteps.ts`,
`createCheckoutSteps.ts`), not the fixture level:

```ts
// steps/createSteps.ts
export function createSteps(app: Pages, weatherShop: string) {
  return {
    product: createProductSteps(app, weatherShop),
    checkout: createCheckoutSteps(app),
  }
}
```

```ts
steps: async ({ app, weatherShop }, use) => {
  await use(createSteps(app, weatherShop))
},
```

```ts
test(`...`, async ({ steps, fakePerson, card }) => {
  await steps.product.setTemperature(temperature)
  await steps.checkout.payWithCard(fakePerson.email, card)
})
```

Worth doing once a third or fourth domain shows up and test signatures start
piling up fixture names (`{ productSteps, checkoutSteps, accountSteps,
adminSteps, ... }`) — not before, since with only two domains separate
fixtures are just as simple and more explicit about what a given test
actually touches.

**Note steps proxy can be considered further

### 4. Move `Payments` out of `helpers/` and into the page/component hierarchy

[helpers/Payments.ts](../helpers/Payments.ts) wraps locators inside the Stripe
checkout iframe and exposes user actions — functionally that's a page/component
object, not a helper. Once the component pattern from #2 is in place, it
becomes a natural `BaseComponent<Locator>` rooted at the Stripe iframe frame,
living alongside first-party pages (e.g. `POM/components/StripeCheckoutForm.ts`)
instead of in a separate, differently-structured folder.

## Test Data & Validation

### 5. Generate test card data in a fixture instead of reading it from `.env`

Stripe's test-mode card numbers aren't secrets — they're publicly documented
at [docs.stripe.com/testing](https://docs.stripe.com/testing#cards). Treating
`CARD_NUMBER`/`EXPIRATION_DATE`/`CVV` as `.env` configuration implies they're
sensitive or environment-specific, when really there's nothing to configure:
the same well-known values work in every environment, for every contributor,
forever. Generate them in the fixture instead, and drop the `.env` requirement
entirely.

**Current implementation** — sourced from `.env`, validated with zod so a
malformed value fails fast instead of silently becoming `''`:

```ts
// test-options.ts — current
const cardEnvSchema = z.object({
  CARD_NUMBER: z.string().regex(/^\d{13,19}$/, 'must be 13-19 digits'),
  EXPIRATION_DATE: z.string().regex(/^\d{2}\/\d{2}$/, 'must be MM/YY'),
  CVV: z.string().regex(/^\d{3,4}$/, 'must be 3-4 digits'),
})

card: async ({}, use) => {
  const parsed = cardEnvSchema.safeParse(process.env)
  if (!parsed.success) {
    throw new Error(`Invalid card env vars:\n${parsed.error.issues.map(i => `  ${i.path.join('.')}: ${i.message}`).join('\n')}`)
  }
  await use({
    number: parsed.data.CARD_NUMBER,
    exp: parsed.data.EXPIRATION_DATE,
    cvv: parsed.data.CVV,
  })
},
```

**Proposed** — generate it. There's no external input, so there's nothing to
validate:

```ts
// test-options.ts — proposed
// Stripe test-mode cards are public, documented values, not secrets:
// https://docs.stripe.com/testing#cards
const STRIPE_TEST_CARDS = {
  success: '4242424242424242',
  decline: '4000000000000002',
} as const

function futureExpiry(yearsAhead = 5): string {
  const now = new Date()
  const month = String(now.getMonth() + 1).padStart(2, '0')
  const year = String((now.getFullYear() + yearsAhead) % 100).padStart(2, '0')
  return `${month}/${year}`
}

card: async ({}, use) => {
  await use({
    number: STRIPE_TEST_CARDS.success,
    exp: futureExpiry(),
    cvv: '123',
  })
},
```

`futureExpiry()` computes a date a few years out instead of hardcoding one
(e.g. `12/34`), so the fixture doesn't quietly start using an expired-looking
date as the years pass.

This also removes `zod`'s only current use in the codebase — if nothing else
ends up needing shape validation, it can come back out of `package.json`. It
has a second payoff for #10: `STRIPE_TEST_CARDS.decline` is a real Stripe test
card that genuinely gets declined, so a negative "payment declined" scenario
can run against the live Stripe integration directly, not only via a mocked
`page.route` response.

**Follow-on changes if adopted**: drop `CARD_NUMBER`/`EXPIRATION_DATE`/`CVV`
from `.env` and `.env.example` (#12) — only `WEATHER_SHOP_URL` (#11) would
remain as genuine environment configuration.

### 6. Move `cosmeticStore` into a typed `test-data/` module

As scenarios grow, move the inline `cosmeticStore` array out of
[tests/WeatherShopperTest.spec.ts](../tests/WeatherShopperTest.spec.ts) into a
dedicated module with typed builder functions, so specs stay focused on flow
and data lives (and is reused) independently:

```ts
// test-data/cosmeticStore.ts
import { CosmeticStore } from "@interfaces/CosmeticStore"

function buildScenario(
  base: Pick<CosmeticStore, 'temperature' | 'category'>,
  product1: string,
  product2: string,
  overrides: Partial<Pick<CosmeticStore, 'product1PriceLevel' | 'product2PriceLevel'>> = {}
): CosmeticStore {
  return {
    ...base,
    product1,
    product2,
    product1PriceLevel: 'min',
    product2PriceLevel: 'min',
    ...overrides,
  }
}

export const cosmeticStore: CosmeticStore[] = [
  buildScenario({ temperature: 15, category: 'moisturizers' }, 'Aloe', 'Almond'),
  buildScenario({ temperature: 35, category: 'sunscreens' }, 'SPF-50', 'SPF-30'),
]
```

### 7. Prepare test data via API where available

Where the system under test exposes setup APIs (seeding a cart, creating an
account), prefer calling them directly through Playwright's `request` fixture
for pure setup rather than driving the UI. This is forward-looking guidance —
the current demo app has no known setup API — but should be the default choice
once this framework is pointed at an app that does, since it's faster and
removes UI flakiness from steps that aren't the thing under test.

## Locators & Stability

### 8. Replace fragile XPath locators

Locators such as `//div[contains(@class, 'col-4')]`, `//td`, and
`//span[text()='${n} item(s)']` (in
[POM/ProductListting.ts](../POM/ProductListting.ts) and
[POM/CheckoutPage.ts](../POM/CheckoutPage.ts)) break easily on markup or copy
changes. Migrate to `getByRole`/`getByText`/`getByTestId` wherever the DOM
supports it, falling back to XPath only where there's no better handle.

### 9. Stub the third-party checkout for most scenarios

Every test currently does a full, live round-trip through the Stripe iframe.
Use `page.route` (already used for the temperature override in
[POM/MainPage.ts](../POM/MainPage.ts)) to stub the Stripe response for most
scenarios, and keep only 1-2 tests exercising the real integration as smoke
tests. This removes a third-party dependency from the majority of the suite's
runtime and flakiness surface.

### 10. Extend coverage with negative, mocked scenarios

Once responses can be stubbed (#9), add negative-path tests that are
impractical against the live integration — declined payment, malformed card
response, timeout — by intercepting and returning a controlled response via
`page.route`, rather than relying on specific Stripe test cards to reproduce
each failure mode live.

## Environment & Configuration

### 11. Don't hardcode the target site in `playwright.config.ts`

The URL is currently a literal in the project config:

```ts
use: { ...devices['Desktop Chrome'], weatherShop: 'https://weathershopper.pythonanywhere.com/' },
```

Read it from an env var with the current URL as a fallback default, so the
suite can be pointed at a different environment (staging, a local instance)
without a code change:

```ts
use: { ...devices['Desktop Chrome'], weatherShop: process.env.WEATHER_SHOP_URL ?? 'https://weathershopper.pythonanywhere.com/' },
```

### 12. Add a `.env.example` file

Today's required variables (`CARD_NUMBER`, `EXPIRATION_DATE`, `CVV`, and the
new `WEATHER_SHOP_URL` from #11) aren't documented anywhere a new contributor
would find them until they read [.github/CLAUDE.md](../.github/CLAUDE.md).

If #5 is adopted, the card variables stop being needed at all — the only
genuine environment configuration left is the target site:

```
WEATHER_SHOP_URL=https://weathershopper.pythonanywhere.com/
```

Until then, the current requirements are:

```
CARD_NUMBER=4242424242424242
CVV=123
EXPIRATION_DATE=12/34
WEATHER_SHOP_URL=https://weathershopper.pythonanywhere.com/
```

## CI/CD & Tooling

### 13. Enable cross-browser coverage

Firefox and WebKit projects are commented out in
[playwright.config.ts](../playwright.config.ts). Re-enable them at least on a
schedule (e.g. nightly), keeping PR CI on Chromium only for speed.

### 14. Run lint, format, and type-check in CI

[.github/workflows/playwright.yml](../.github/workflows/playwright.yml)
currently only runs `playwright test`. `npm run check` (lint + format check)
already exists but isn't wired in. Add it — and a `tsc --noEmit` step — before
the test step, so these gate merges instead of only being caught by whoever
happens to look:

```yaml
- name: Lint, format, and type-check
  run: npm run check
```

### 15. Capture screenshots and video on failure

Only trace-on-first-retry is configured today. Add failure-only artifacts to
speed up triage in CI:

```ts
use: {
  trace: 'on-first-retry',
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
},
```

### 16. Add the GitHub Actions reporter

`reporter: 'html'` produces a downloadable artifact but nothing visible in the
GitHub UI while or after a run. Split by environment so CI also gets inline PR
annotations:

```ts
reporter: process.env.CI
  ? [['github'], ['html', { open: 'never' }]]
  : 'html',
```

### 17. Add run commands to `package.json` scripts

Common commands are currently only documented via ad hoc `npx` invocations.
Promote them to scripts for discoverability:

```json
"scripts": {
  "test": "playwright test",
  "test:headed": "playwright test --headed",
  "test:ui": "playwright test --ui",
  "report": "playwright show-report"
}
```

### 18. Support tag/grep filtering in the CI pipeline

Once scenarios are tagged (e.g. `@smoke`, `@negative`), extend the CI workflow
to run a filtered subset — useful for keeping a fast smoke run on every PR
while a fuller/negative suite runs less frequently:

```yaml
- name: Run smoke tests
  run: npx playwright test --grep @smoke
```

## Suggested sequencing

1. **Bug fixes & type-check gate** — `paymentProvider` dead field, `FakePerson`
   locale/map mismatch, wire `tsc --noEmit` into CI (prerequisite for trusting
   everything below).
2. **CI hygiene** — #14, #15, #16, #17 (low risk, immediate payoff).
3. **Stability** — #8 (locators), #9/#10 (stub the checkout, add negative
   coverage).
4. **Architecture** — #2 (components), #3 (steps), #4 (move `Payments`) —
   larger refactors, worth doing once the suite has enough specs to justify
   the structure.
5. **Environment & data** — #6, #7, #11, #12, #18 as the suite and the
   application under test grow.
