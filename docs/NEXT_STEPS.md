# Next step: Kroger API check

This is the first part of milestone M1 in [DESIGN.md](DESIGN.md). Do it before building anything else, because the price, matching and costing design depends on the results. The Kroger details in the design come from third-party docs and haven't been tested against the live API.

## 1. Read the Acceptable Use Policy
[Kroger Acceptable Use Policy](https://developer.kroger.com/documentation/public/getting-started/acceptable-use)

- [ ] Can prices be stored, and for how long? (The design keeps the latest two successful syncs.)
- [ ] Can prices be shown on a public site?
- [ ] Can prices be combined with other data, such as recipes?

If public display isn't allowed, the public demo will use made-up prices (DESIGN.md §12).

## 2. Register the app
At [developer.kroger.com](https://developer.kroger.com/manage/apps/register), under **Manage → Apps → Register**. These steps come from third-party guides, so the form may differ.

- [ ] **Name:** "Discount Recipes" (it reportedly can't contain "Kroger")
- [ ] **Environment:** Production (reportedly can't be changed later)
- [ ] **API products:** Products and Locations only
- [ ] **Redirect URI:** leave blank, or use `http://localhost:8000/callback` if required
- [ ] Copy the client secret straight away; it's reportedly shown only once
- [ ] Save the credentials in `.env` in the project root (gitignored; never commit it):

```
KROGER_CLIENT_ID=
KROGER_CLIENT_SECRET=
KROGER_LOCATION_ID=
```

## 3. Choose the store
- [ ] Use the Locations API to find nearby stores by ZIP code
- [ ] Set `KROGER_LOCATION_ID` in `.env`

## 4. Test about 20 ingredients
Write a small script that searches for about 20 common ingredients at the chosen store. Include a mix of meat, produce, dairy, canned goods and spices. Record:

- [ ] How often `regular`, `promo` and a parseable `size` are returned
- [ ] What `promo` contains when there is no sale (null, zero or the regular price)
- [ ] The possible `soldBy` values, and whether weight-priced items are priced per pound
- [ ] What `regularPerUnitEstimate` and `promoPerUnitEstimate` contain for weight-priced items
- [ ] Whether `effectiveDate` and `expirationDate` hold real sale dates (the documentation example has `9999-12-31` placeholders)
- [ ] Whether a product ever has more than one entry in `items`, and if so, which one to use
- [ ] Whether search results are relevant enough for automatic matching
- [ ] Whether `categories` is returned and filled in reliably
- [ ] How often `itemInformation` weights (`netWeight`, `averageWeightPerUnit`) are present, and their unit formats
- [ ] The maximum page size, and whether one lookup can fetch several products

Use `items[].price` (the store's price), not `nationalPrice`.

Don't commit raw Kroger responses.

## 5. Decide
- [ ] Update DESIGN.md (§4.2, §7.3, §7.4) with what was learned
- [ ] If the data and terms are good enough, continue with the rest of M1. If not, revisit the price source.
