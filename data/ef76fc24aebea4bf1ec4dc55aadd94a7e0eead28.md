# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: specs/products-inventory/expiry-date.spec.ts >> setting a product expiry date persists after reload
- Location: tests/specs/products-inventory/expiry-date.spec.ts:15:5

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('button', { name: 'Save', exact: true })
Expected: visible
Timeout: 5000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" with timeout 5000ms
  - waiting for getByRole('button', { name: 'Save', exact: true })

```

```yaml
- complementary:
  - img "Lensy Admin"
  - text: Admin
  - navigation:
    - link "Dashboard":
      - /url: /
    - link "Orders":
      - /url: /orders
    - button "Store"
    - link "Products":
      - /url: /products
    - link "Categories":
      - /url: /categories
    - link "Brands":
      - /url: /brands
    - link "Lens Powers":
      - /url: /lens-powers
    - link "Eyeglass Options":
      - /url: /eyeglass-options
    - button "Content"
    - link "Analytics":
      - /url: /analytics
    - button "Marketing"
    - link "Customers":
      - /url: /customers
    - link "Suppliers":
      - /url: /suppliers
    - link "Supplier Requests":
      - /url: /supplier-requests
    - link "Drivers":
      - /url: /drivers
    - link "Shipping":
      - /url: /shipping
    - link "Reviews":
      - /url: /reviews
    - link "Team":
      - /url: /team
  - link "Localization":
    - /url: /localization
  - link "Footer":
    - /url: /footer
  - link "Settings":
    - /url: /settings
  - button "Logout"
  - button
- banner:
  - button "Search... ⌘ K"
  - button "Language"
  - button "Theme"
  - button "TA Test Super Admin"
- main:
  - heading "Products" [level=1]
  - paragraph: 6623 products in your catalog
  - button "Import"
  - button "Export"
  - button "Add Product"
  - textbox "Search products..."
  - combobox: All
  - combobox: All
  - table:
    - rowgroup:
      - row "Select all products on this page Main Image Product Name SKU Status Published Stock Base Price":
        - columnheader "Select all products on this page":
          - checkbox "Select all products on this page"
        - columnheader "Main Image"
        - columnheader "Product Name"
        - columnheader "SKU"
        - columnheader "Status"
        - columnheader "Published"
        - columnheader "Stock"
        - columnheader "Base Price"
        - columnheader
    - rowgroup:
      - row "Select product Total 30 Monthly Toric Total 30 Monthly Toric Alcon - Active Yes Backorders Toric KWD 44.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Total 30 Monthly Toric":
          - img "Total 30 Monthly Toric"
        - cell "Total 30 Monthly Toric Alcon":
          - paragraph: Total 30 Monthly Toric
          - paragraph: Alcon
        - cell "-"
        - cell "Active"
        - cell "Yes"
        - cell "Backorders Toric"
        - cell "KWD 44.000"
        - cell:
          - button
      - row "Select product Gold Gold Amara - Draft No Backorders Per Power KWD 12.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Gold":
          - img "Gold"
        - cell "Gold Amara":
          - paragraph: Gold
          - paragraph: Amara
        - cell "-"
        - cell "Draft"
        - cell "No"
        - cell "Backorders Per Power"
        - cell "KWD 12.000"
        - cell:
          - button
      - row "Select product Define mystic style Define mystic style Johnson & Johnson SKU146325 Active Yes Per Power KWD 24.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Define mystic style":
          - img "Define mystic style"
        - cell "Define mystic style Johnson & Johnson":
          - paragraph: Define mystic style
          - paragraph: Johnson & Johnson
        - cell "SKU146325"
        - cell "Active"
        - cell "Yes"
        - cell "Per Power"
        - cell "KWD 24.000"
        - cell:
          - button
      - row "Select product Define Radiant timeless Define Radiant timeless Johnson & Johnson SKU214369 Active Yes Per Power KWD 24.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Define Radiant timeless":
          - img "Define Radiant timeless"
        - cell "Define Radiant timeless Johnson & Johnson":
          - paragraph: Define Radiant timeless
          - paragraph: Johnson & Johnson
        - cell "SKU214369"
        - cell "Active"
        - cell "Yes"
        - cell "Per Power"
        - cell "KWD 24.000"
        - cell:
          - button
      - row "Select product Venus Venus Bella SKU328594 Active Yes Per Power KWD 14.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Venus":
          - img "Venus"
        - cell "Venus Bella":
          - paragraph: Venus
          - paragraph: Bella
        - cell "SKU328594"
        - cell "Active"
        - cell "Yes"
        - cell "Per Power"
        - cell "KWD 14.000"
        - cell:
          - button
      - row "Select product Mocha Mousse Mocha Mousse DESIO - Active Yes Toric KWD 20.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Mocha Mousse":
          - img "Mocha Mousse"
        - cell "Mocha Mousse DESIO":
          - paragraph: Mocha Mousse
          - paragraph: DESIO
        - cell "-"
        - cell "Active"
        - cell "Yes"
        - cell "Toric"
        - cell "KWD 20.000"
        - cell:
          - button
      - row "Select product Ash brown Bella - Active No Per Power KWD 7.500":
        - cell "Select product":
          - checkbox "Select product"
        - cell
        - cell "Ash brown Bella":
          - paragraph: Ash brown
          - paragraph: Bella
        - cell "-"
        - cell "Active"
        - cell "No"
        - cell "Per Power"
        - cell "KWD 7.500"
        - cell:
          - button
      - row "Select product Shark Shark Flora SKU489157 Active Yes Per Power KWD 10.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Shark":
          - img "Shark"
        - cell "Shark Flora":
          - paragraph: Shark
          - paragraph: Flora
        - cell "SKU489157"
        - cell "Active"
        - cell "Yes"
        - cell "Per Power"
        - cell "KWD 10.000"
        - cell:
          - button
      - row "Select product Mocha Mocha Flora SKU723986 Active Yes Per Power KWD 10.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Mocha":
          - img "Mocha"
        - cell "Mocha Flora":
          - paragraph: Mocha
          - paragraph: Flora
        - cell "SKU723986"
        - cell "Active"
        - cell "Yes"
        - cell "Per Power"
        - cell "KWD 10.000"
        - cell:
          - button
      - row "Select product Sea Salt Sea Salt Flora SKU486753 Active Yes Per Power KWD 10.000":
        - cell "Select product":
          - checkbox "Select product"
        - cell "Sea Salt":
          - img "Sea Salt"
        - cell "Sea Salt Flora":
          - paragraph: Sea Salt
          - paragraph: Flora
        - cell "SKU486753"
        - cell "Active"
        - cell "Yes"
        - cell "Per Power"
        - cell "KWD 10.000"
        - cell:
          - button
  - text: Rows per page
  - combobox: "10"
  - text: Showing 1 to 10 of 6623 results
  - button [disabled]
  - button [disabled]
  - text: Page 1 of 663
  - button
  - button
- region "Notifications alt+T"
- alert
```

# Test source

```ts
  1   | import { Page, expect } from '@playwright/test';
  2   | import { env } from '../support/env';
  3   | 
  4   | export class AdminProductFormPage {
  5   |   constructor(private page: Page) {}
  6   | 
  7   |   async expectLoaded() {
  8   |     // `exact: true` matches save()'s own matcher below (the Save button's text stays "Save"
  9   |     // while idle and only changes while a save is in-flight, but keeping both matchers in sync
  10  |     // avoids the two silently drifting apart).
> 11  |     await expect(this.page.getByRole('button', { name: 'Save', exact: true })).toBeVisible();
      |                                                                                ^ Error: expect(locator).toBeVisible() failed
  12  |   }
  13  | 
  14  |   async save() {
  15  |     // The Save button is disabled while the mutation is in-flight (`isSaving`). Wait for
  16  |     // the persistence to complete before returning, rather than just firing the click and
  17  |     // moving on — prevents callers from immediately doing `await adminPage.reload()` while
  18  |     // the PATCH is still in-flight (which would abort the request and lose the mutation).
  19  |     // Wait for the save API response to settle before returning. Confirmed live: the save
  20  |     // endpoint is a PATCH to Supabase REST API at `/rest/v1/st_products`.
  21  |     const saveSettled = this.page.waitForResponse(
  22  |       (response) => response.url().includes('/rest/v1/st_products') && response.request().method() === 'PATCH',
  23  |     );
  24  |     await this.page.getByRole('button', { name: 'Save', exact: true }).click();
  25  |     const response = await saveSettled;
  26  |     // `waitForResponse` matches on URL/method alone, so a 4xx/5xx response looks identical to a
  27  |     // successful one to every caller unless this checks the status too.
  28  |     expect(response.ok(), `Save PATCH to ${response.url()} returned ${response.status()}`).toBeTruthy();
  29  |   }
  30  | 
  31  |   // Confirmed live (see README.md's "Known Environment Bugs"): clicking Save unconditionally
  32  |   // clears the product's category (`category_ids`/`category_id` both come back empty) even on a
  33  |   // save that never touched the Category widget at all -- reproduced repeatedly against real
  34  |   // products via the API response, not just the UI. The only way found to make a category
  35  |   // survive a save is to actually toggle its checkbox off then back on during this same page
  36  |   // session immediately before clicking Save (merely having it already checked on page load
  37  |   // isn't enough), and even that isn't fully reliable -- it can still occasionally not stick.
  38  |   // Hoisted here (originally written only inside toric-preorder-storefront.spec.ts, now renamed
  39  |   // preorder-storefront.spec.ts) so every products-inventory spec that saves a product with a
  40  |   // real category gets the same defense instead of a bare `save()` silently wiping it -- see C1
  41  |   // in this sub-project's final whole-branch review.
  42  |   //
  43  |   // Callers must pass the exact visible name of ONE of the product's own category checkboxes
  44  |   // (e.g. "Sun Glasses") -- this only re-affirms that single category, it doesn't discover or
  45  |   // restore a product's full category set on its own.
  46  |   async saveReaffirmingCategory(categoryName: string) {
  47  |     const editUrl = this.page.url();
  48  |     const productIdMatch = editUrl.match(/\/products\/([^/]+)\/edit/);
  49  |     if (!productIdMatch) throw new Error(`Could not extract product id from edit URL: ${editUrl}`);
  50  |     const productApiUrl = new URL(`api/st/products/${productIdMatch[1]}`, env.adminUrl()).toString();
  51  |     const categoryCheckbox = this.page.getByRole('checkbox', { name: categoryName, exact: true });
  52  | 
  53  |     const reaffirm = async () => {
  54  |       await expect(categoryCheckbox).toHaveAttribute('aria-checked', 'true');
  55  |       // Whatever underlying form-state library backs this form appears to only include a field
  56  |       // in its submitted payload once the user has "touched" it, not merely because its current
  57  |       // value happens to already be correct -- so this always toggles off-then-on (dirtying it)
  58  |       // rather than skipping when it's already checked.
  59  |       await categoryCheckbox.click();
  60  |       await expect(categoryCheckbox).toHaveAttribute('aria-checked', 'false');
  61  |       // A short settle delay between the two clicks and before returning: confirmed live that
  62  |       // this toggle can still lose the race and get excluded from the very next Save's payload
  63  |       // even though both clicks land and both intermediate `aria-checked` assertions pass -- the
  64  |       // visual state is correct but whatever debounced form-state sync feeds the actual submit
  65  |       // hasn't caught up yet. There's no real event to wait on here (no network request fires
  66  |       // for a local checkbox toggle), so this is a pragmatic delay, not a proper signal.
  67  |       await this.page.waitForTimeout(300);
  68  |       await categoryCheckbox.click();
  69  |       await expect(categoryCheckbox).toHaveAttribute('aria-checked', 'true');
  70  |       await this.page.waitForTimeout(300);
  71  |     };
  72  | 
  73  |     // Confirmed live that even the toggle-dirty trick above doesn't make the category survive
  74  |     // Save with full reliability -- across repeated real runs it can still occasionally come
  75  |     // back empty, for reasons that couldn't be pinned down further as a black box (no app source
  76  |     // available for this specific propagation quirk). Rather than ship a fix that "usually"
  77  |     // avoids further damaging the product's category, this verifies the actual persisted result
  78  |     // against the API directly and retries the whole thing (fresh navigation included) up to 3
  79  |     // times, only giving up with a hard failure if the category genuinely won't stick.
  80  |     let categoryPersisted = false;
  81  |     for (let attempt = 1; attempt <= 3 && !categoryPersisted; attempt++) {
  82  |       if (attempt > 1) {
  83  |         await this.page.goto(editUrl);
  84  |         await this.expectLoaded();
  85  |       }
  86  |       await reaffirm();
  87  |       await this.save();
  88  | 
  89  |       // A short settle delay before reading back: confirmed live that an immediate GET right
  90  |       // after save()'s PATCH resolves can still read stale (empty) category_ids even when the
  91  |       // save actually did persist the category correctly -- this app is served from Cloudflare
  92  |       // Workers, and the mismatch is consistent with edge-cache propagation lag on the read path
  93  |       // rather than the write itself failing. Without this delay the loop can burn through all 3
  94  |       // attempts (and their real Save calls) chasing a false negative instead of confirming a
  95  |       // write that already succeeded.
  96  |       await this.page.waitForTimeout(500);
  97  |       const response = await this.page.request.get(productApiUrl);
  98  |       const body: { data?: { category_ids?: string[] } } = await response.json();
  99  |       categoryPersisted = Array.isArray(body.data?.category_ids) && body.data.category_ids.length > 0;
  100 |     }
  101 |     expect(categoryPersisted, 'category_ids came back empty after save, even after 3 attempts').toBe(true);
  102 |   }
  103 | 
  104 |   async getExpiryDate(): Promise<string> {
  105 |     return this.page.getByLabel('Expiry Date').inputValue();
  106 |   }
  107 | 
  108 |   async setExpiryDate(date: string) {
  109 |     await this.page.getByLabel('Expiry Date').fill(date);
  110 |   }
  111 | 
```