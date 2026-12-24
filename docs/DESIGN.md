# Discount Recipes — Design Document

| | |
|---|---|
| **Status** | Draft (revision 3: Kroger API replaces manual H-E-B deal uploads; single store. Dataset checks from M1 recorded) |
| **Author** | jeffclai7 |
| **Last updated** | 2026-12-23 |

---

## 1. Overview

Grocery prices change every week, but turning *"what's on sale at my Kroger"* into *"what should I cook"* is still done by hand. **Discount Recipes** pulls current regular and promo prices for one Kroger store from the Kroger API, matches them against a recipe dataset, and ranks recipes by how much money the current sales save on them.

**Input:** current prices at one configured Kroger store.
**Output:** a ranked list of recipes. Each one shows its estimated savings in dollars, the percentage saved on the recipe's cost, what you'd pay at checkout, and which ingredients are on sale.

> *Save ~$3.98 (26%) — Chicken Fajitas: chicken thighs 40% off, bell peppers $0.79 each. Recipe uses ~$11.42 · At checkout ~$18.17.*

The recipe data comes from the Kaggle dataset **[Epicurious – Recipes with Rating and Nutrition](https://www.kaggle.com/datasets/hugodarwood/epirecipes)**. It was chosen over larger datasets such as Food.com because its ingredient lines are expected to include **quantities**, which makes dollar estimates possible rather than only a relative score.

## 2. Goals and non-goals

### Goals
- Show the recipes that give the most value from current sales at **one configured Kroger store**.
- Refresh prices automatically every day through a **pluggable source**: a common `PriceSource` interface (§4.2), so the way prices arrive can change without touching costing or ranking. v1 uses the Kroger API.
- Parse recipe ingredient lines into quantity, unit and ingredient, and convert them to standard units.
- Match each ingredient to a Kroger product, and estimate each recipe's **regular cost**, **sale cost** and **savings**, both for the **amount the recipe uses** and for **what you'd pay at checkout** buying whole packages.
- Rank recipes by value. Filter by dietary category, minimum rating and maximum estimated cost.
- Explain every recommendation with a cost breakdown per ingredient.
- Show solid engineering: typed code, automated tests, CI/CD and a deployed demo.

### Non-goals (v1)
- User accounts, saved preferences or a personal pantry.
- Shopping-list export, adding to a Kroger cart or ordering online.
- **More than one store**, a store picker, or grocery chains outside the Kroger family.
- Digital coupons, BOGO and multi-buy offers, unless they turn out to be reflected in the API's `promo` price (§4.2).
- Price history or price alerts.
- Filtering by cook time (the dataset has no time field).
- Exact prices for every ingredient. Ingredients we can't price are marked **unpriced**, not guessed.

## 3. User stories

| As a… | I want to… | So that… |
|---|---|---|
| Shopper | see the top recipes by savings at my Kroger store today | I can plan meals around the sales |
| Shopper | filter by category (e.g. *Vegetarian*), minimum rating and maximum cost | the results fit my diet and budget |
| Shopper | see each ingredient's quantity, its regular and sale cost, and what I'll pay at checkout for whole packages | I trust the estimate and know what I'll spend |
| Shopper | sort by checkout savings instead of the default score | I can find what saves the most at the register |
| Shopper | see when prices were last updated | I know how current the estimates are |
| Admin | have prices sync daily, and trigger a sync by hand | the recommendations stay current without data entry |
| Admin | see whether recent syncs succeeded and what they couldn't price | I notice problems quickly |
| Admin | review uncertain ingredient-to-product matches and pick the right product | matching gets better over time |
| Admin | set a fallback price for an ingredient Kroger doesn't return | more recipes can be costed |

## 4. Data sources

### 4.1 Epicurious recipes

| Property | Value |
|---|---|
| Kaggle ID | `hugodarwood/epirecipes` |
| Pinned version | **2** |
| Size | 20,054 non-empty recipes, 199,030 ingredient lines (~90 MB) |
| Last updated | 2017-02 |
| License | Listed as **Unknown** |
| Primary file | `full_format_recipes.json` |

**Fields used** (from `full_format_recipes.json`): `title`, `desc`, `date`, `categories`, `ingredients`, `directions`, `calories`, `fat`, `protein`, `sodium`, `rating`.

`epi_r.csv` has the same recipes as about 680 yes/no category columns. We don't need it, because the JSON already has `categories`.

**Quantities (confirmed in M1, 2026-12-20):** each ingredient is a free-text line, e.g. `"2 (15-ounce) cans black beans, rinsed"`. In version 2, **91%** of the 199,030 lines start with a digit or fraction character. This is a rough check: it doesn't count spelled-out quantities ("one", "a pinch"), and most lines without a number are staples such as "salt and pepper". The costing design can rely on quantities.

**Known data-quality issues** (the ETL must handle all of them):
- duplicate titles and empty or all-null records
- extreme nutrition values (data entry errors)
- `rating` is one average with no rating count, and `0` probably means unrated
- no servings or cook-time fields

#### Getting the data
The dataset is downloaded with the Kaggle API, through the [`kagglehub`](https://github.com/Kaggle/kagglehub) library, inside the ETL:

```python
DATASET_VERSION = 2
path = kagglehub.dataset_download(f"hugodarwood/epirecipes/versions/{DATASET_VERSION}")
```

- **The version is pinned to 2**, so every environment loads the same data. Without a pinned version, kagglehub may contact Kaggle on every run to check for a newer one.
- **The cache lives inside the project.** kagglehub caches in `~/.cache/kagglehub` by default; we set `KAGGLEHUB_CACHE=data/kagglehub` (in `.env`, loaded by the ETL at startup) so the download stays in the project's gitignored `data/` folder. The first run downloads about 90 MB; later runs find that version in the cache and make no network calls.
- **Kaggle only serves files; it can't answer queries.** The ETL loads the data into our database, and the API server never calls Kaggle.
- **No credentials are needed.** kagglehub downloads public datasets anonymously; this was confirmed in M1. If Kaggle ever starts requiring sign-in for this dataset, set `KAGGLE_API_TOKEN` (created under Kaggle → Settings → API) where the ETL runs.
- **Production** runs the ETL as a Render one-off job that loads Postgres (§10). It does not run when the server starts.
- **License:** because the license is unknown, no dataset content is ever committed or republished. That includes test fixtures and evaluation files (see below and §11). The README credits the source.

#### Test fixtures
CI never downloads the dataset. Tests use about 50 **handwritten, made-up recipes** in the same JSON format, stored in `backend/tests/fixtures/recipes_sample.json`. Because they're written by hand, they're free of license concerns, and every edge case is there on purpose:

- package sizes inside a quantity (`2 (15-ounce) cans`)
- ranges (`2–3 garlic cloves`) and mixed fractions (`1 1/2 pounds`)
- lines with no quantity (`salt and freshly ground pepper`)
- volume-measured ingredients that need a density (`2 cups flour`) and counted ones that need an each-weight (`2 onions`)
- an ingredient with no conversion data (to produce **unpriced**)
- a duplicate recipe, an empty record, an unrated recipe (`rating = 0`) and an extreme calorie value

### 4.2 Kroger prices

Prices come from Kroger's public **Products API**. The details below come from the example request and response in Kroger's Products API documentation, and from third-party copies of it ([Products API](https://www.val.town/embed/x/bgschiller/personalShopper/docs/kroger-products.md), [`kroger-api` client](https://github.com/CupOfOwls/kroger-api)). The example uses placeholder values, so M1 confirms them against the live API before anything is built on them.

Kroger also lists a **Catalog API** (v1 and v2), but it appears to be available only to partners with a signed agreement, so it isn't used.

| Property | Value |
|---|---|
| Products API | Searches products by term, or looks them up by ID. Prices are returned only when `filter.locationId` is set |
| Locations API | Finds stores and their `locationId` |
| Auth | OAuth2 client credentials with the `product.compact` scope. No customer sign-in |
| Rate limits | Products: 10,000 calls/day. Locations: 1,600 calls/day per endpoint |
| Price fields | `regular` and `promo`, under `items[].price` |
| Package fields | `size` (text, e.g. `"1 gal"`) and `soldBy` (e.g. `"unit"`) |

#### Response fields
A product in the response has an `items` list; each item carries its own price, size and `soldBy`.

| Field | Use |
|---|---|
| `upc` (same as `productId` in the example) | **Used:** `upc`, the product key |
| `description` | **Used:** `name`, the text the matcher scores (§7.3) |
| `brand` | **Used:** `brand`; removed from the name before matching |
| `items[].price.regular`, `items[].price.promo` | **Used:** `regular_price`, `promo_price`. This is the configured store's price |
| `items[].size`, `items[].soldBy` | **Used:** `size_text`, `sold_by` |
| `categories` (e.g. `["Dairy"]`) | **Candidate:** filter out non-food products when matching (§7.3) |
| `items[].price.effectiveDate`, `expirationDate` | **Candidate:** sale start and end dates, if live responses hold real dates (the example has `9999-12-31` placeholders) |
| `items[].price.regularPerUnitEstimate`, `promoPerUnitEstimate` | **Candidate:** for weight-priced items, possibly the price per pound (§7.4) |
| `itemInformation.netWeight`, `averageWeightPerUnit` (e.g. `"8.62 [lb_av]"`) | **Candidate:** package weight when `size` can't be parsed, or the weight of one unit for items sold each. Needs its own small unit parser |
| `items[].inventory.stockLevel` | **Candidate:** skip out-of-stock products when matching |
| `productPageURI` | **Candidate:** link to the product on kroger.com from the cost breakdown |
| `items[].nationalPrice` | **Not used:** it isn't the configured store's price |
| Aisle locations, images, nutrition, allergens, fulfillment, ratings | **Not used**, and not stored |

Candidate fields are adopted, and added to `ProductPrice`, only after M1 shows what live responses contain.

**What the API doesn't give us:**
- **No "list all sales" endpoint was found.** We search for each ingredient and check whether its product has a promo price.
- **Promo dates are unconfirmed.** The response has `effectiveDate` and `expirationDate` fields, but the documentation example holds only placeholders. Until M1 shows real dates, the UI shows "prices as of" a time, not when a sale ends.
- **No offer type was found.** BOGO, multi-buy and digital-coupon savings may be missing, so savings can be understated.

#### Single store
v1 serves one store, set by `KROGER_LOCATION_ID`. A one-time helper, `python -m backend.prices.find_store --zip <ZIP>`, uses the Locations API to list nearby stores and their IDs. The store's name and address are saved at the first sync for display.

There is no store picker, and API paths don't include a store. Each sync records its `location_id`, so prices from different stores are never mixed if the setting changes.

#### Price source interface
Prices are loaded through an **interface**, a contract that says *what* a price source must do, not *how*:

```python
class PriceSource(Protocol):
    def search(self, term: str) -> list[ProductPrice]: ...
    def lookup(self, upcs: list[str]) -> list[ProductPrice]: ...
```

`search` finds candidate products for an ingredient (§7.3). `lookup` refreshes the prices of products already chosen. Any class with matching methods counts as a `PriceSource` (checked by mypy).

| Adapter | Phase | Notes |
|---|---|---|
| `KrogerApiSource` | v1 | Calls the Kroger API for the configured store. Caches the access token, retries temporary failures with backoff, and stops at a daily call budget |
| `FakePriceSource` | Tests, local demo | Returns handwritten products from a fixture file, so no credentials are needed |

**`ProductPrice` schema** (a Pydantic model, so every field is validated when it's loaded)

| Field | Type | Example |
|---|---|---|
| `upc` | str | `"0000000000001"` |
| `name` | str | `"Boneless Skinless Chicken Thighs"` |
| `brand` | str? | `"Kroger"` |
| `size_text` | str? | `"1 lb"`, as returned by the API |
| `sold_by` | str? | `"unit"` or `"weight"` |
| `regular_price` | decimal? | `3.49` |
| `promo_price` | decimal? | `2.09`; null when there is no sale |
| `fetched_at` | datetime | `2026-12-19T10:00:00Z` |

A product is **on sale** when `promo_price` is above zero and below `regular_price`. A long-term price reduction that Kroger shows as a lower `regular` price is not a sale.

#### Daily sync
A scheduled job refreshes prices **once a day**:
1. Look up the current price of every ingredient's selected product.
2. Search for ingredients that have no selected product, or whose product no longer returns a price.
3. Save the prices, then recompute recipe costs.

**Call budget:** even at one call per ingredient, 500 ingredients use about 500 of the 10,000 daily calls.

**Failed syncs:** results become visible only when the whole sync succeeds. Until then the app keeps serving the last successful sync, with its "prices as of" time.

**Retention:** only the latest two successful syncs are kept. Kroger's [Acceptable Use Policy](https://developer.kroger.com/documentation/public/getting-started/acceptable-use) must be checked in M1 for rules on storing and publicly displaying prices, and this design adjusted if needed. No Kroger responses are committed to the repo; test fixtures are handwritten.

#### Questions to answer in M1
Run about 20 common ingredients against the real store and record:
- how often `regular`, `promo` and a parseable `size` are returned
- what `promo` contains when there is no sale (null, zero or the regular price)
- the possible `soldBy` values, and whether weight-priced items are priced per pound
- what `regularPerUnitEstimate` and `promoPerUnitEstimate` contain for weight-priced items
- whether `effectiveDate` and `expirationDate` hold real sale dates
- whether a product ever has more than one entry in `items`, and if so, which one to use
- whether search results are relevant enough for automatic matching, and whether `categories` is filled in reliably
- how often `itemInformation` weights are present, and their unit formats
- the maximum page size, and whether one `lookup` call can fetch several products

### 4.3 Fallback prices

To calculate savings and percent saved, we need regular prices for **every** ingredient, not only the ones on sale. Kroger's `regular` price covers most of them. For ingredients Kroger doesn't return, an optional `fallback_prices` table holds a package price and size entered by hand. It is seeded from `seed/fallback_prices.csv` and edited on the admin page.

A fallback price is used only when there is no Kroger price, never counts as a sale, and is labeled as a manual estimate in the cost breakdown.

## 5. System architecture

```mermaid
flowchart LR
    subgraph Offline["Offline / batch"]
        K[(Kaggle<br/>epirecipes)] -->|kagglehub, pinned version| ETL[Recipe ETL<br/>clean → parse → canonicalize]
        SEED[(Seed CSVs<br/>ingredients, fallback prices)]
    end

    subgraph Daily["Daily price sync"]
        KR[Kroger API<br/>one store] --> SRC[PriceSource<br/>search / lookup]
        SRC --> M[Product matcher<br/>filter → score → review queue]
        M --> PP[Price normalizer<br/>price per base unit]
        PP --> SC[Costing & scoring engine]
    end

    SEED --> DB[(Postgres / SQLite)]
    ETL --> DB
    DB -->|ingredients, selected products| SRC
    PP --> DB
    SC --> DB
    DB --> API[FastAPI service]
    API --> UI[React SPA]
```

| Component | Responsibility |
|---|---|
| **Recipe ETL** | Download the pinned dataset, remove duplicates and bad records, parse ingredient lines, map names to canonical ingredients, write recipes plus an inverted index from ingredient to recipes |
| **Price source** | Authenticate with Kroger, search and look up products for the configured store, and return validated `ProductPrice` objects |
| **Product matcher** | Choose a Kroger product for each canonical ingredient; send uncertain choices to the review queue |
| **Price normalizer** | Parse package sizes and turn prices into a price per base unit ($/g, $/ml, $/each) |
| **Costing & scoring engine** | For each sync, estimate amount-used and checkout costs for affected recipes, rank them, and save the results with their breakdown |
| **FastAPI service** | Read-only recommendation endpoints, and admin endpoints for syncs, matches and fallback prices |
| **React SPA** | Recommendations, recipe detail, admin tools |

### Daily update flow

```mermaid
sequenceDiagram
    participant Job as Scheduled job
    participant PS as PriceSource
    participant K as Kroger API
    participant M as Matcher
    participant S as Costing/Scoring
    participant DB
    participant API as FastAPI
    actor Shopper

    Job->>DB: create sync_run (running)
    Job->>PS: lookup(selected products)
    PS->>K: GET products (locationId)
    K-->>PS: regular + promo prices
    Job->>PS: search(ingredients without a usable product)
    PS->>K: GET products (term, locationId)
    K-->>PS: candidates
    Job->>M: match(ingredient, candidates)
    M->>DB: ingredient_products + review queue
    Job->>DB: insert product_prices
    Job->>S: recompute(sync)
    S->>DB: read affected recipes (inverted index)
    S->>DB: insert recipe_costs
    Job->>DB: mark sync_run succeeded

    Shopper->>API: GET /recommendations
    API->>DB: read recipe_costs of latest successful sync
    API-->>Shopper: ranked recipes + breakdown
```

The job runs `python -m backend.sync`. An admin can start the same sync with `POST /admin/sync`, which replies `202 Accepted` and runs it as a FastAPI background task. Only one sync runs at a time; a second request gets `409 Conflict`. A run still marked running after an hour is treated as failed, so a crash can't block later syncs.

All heavy work happens **during the sync**. Shopper requests never call Kroger; they only read precomputed results with one indexed query.

## 6. Data model

```mermaid
erDiagram
    STORES ||--o{ SYNC_RUNS : synced_by
    SYNC_RUNS ||--o{ PRODUCT_PRICES : contains
    SYNC_RUNS ||--o{ RECIPE_COSTS : produces
    PRODUCTS ||--o{ PRODUCT_PRICES : priced_at
    PRODUCTS ||--o{ INGREDIENT_PRODUCTS : candidate_for
    CANONICAL_INGREDIENTS ||--o{ INGREDIENT_PRODUCTS : matched_to
    CANONICAL_INGREDIENTS ||--o{ RECIPE_INGREDIENTS : referenced_by
    CANONICAL_INGREDIENTS ||--o{ INGREDIENT_ALIASES : known_as
    CANONICAL_INGREDIENTS ||--o| FALLBACK_PRICES : priced_by
    RECIPES ||--o{ RECIPE_INGREDIENTS : contains
    RECIPES ||--o{ RECIPE_COSTS : priced_as

    STORES {
        string location_id PK
        string name
        string address
    }
    SYNC_RUNS {
        int id PK
        string location_id FK
        string status
        datetime started_at
        datetime finished_at
        int api_calls
        int priced_count
        int unpriced_count
        string error
    }
    PRODUCTS {
        string upc PK
        string name
        string brand
        string size_text
        float size_qty
        string size_unit
        string sold_by
    }
    PRODUCT_PRICES {
        int sync_id PK, FK
        string upc PK, FK
        decimal regular_price
        decimal promo_price
        datetime fetched_at
    }
    CANONICAL_INGREDIENTS {
        int id PK
        string name
        string search_term
        string category
        bool is_staple
        float density_g_per_ml
        float each_weight_g
    }
    INGREDIENT_PRODUCTS {
        int ingredient_id PK, FK
        string upc PK, FK
        float confidence
        string method
        bool selected
        bool confirmed
    }
    INGREDIENT_ALIASES {
        string alias PK
        int ingredient_id FK
    }
    FALLBACK_PRICES {
        int ingredient_id PK, FK
        decimal pkg_price
        float pkg_size
        string pkg_unit
        date updated_at
    }
    RECIPES {
        int id PK
        string title
        string description
        json directions
        json categories
        float rating
        float calories
    }
    RECIPE_INGREDIENTS {
        int recipe_id PK, FK
        int position PK
        string raw_line
        int ingredient_id FK
        float quantity
        string unit
        float normalized_qty
        string normalized_unit
        float parse_confidence
    }
    RECIPE_COSTS {
        int sync_id PK, FK
        int recipe_id PK, FK
        decimal regular_cost
        decimal sale_cost
        decimal savings
        float savings_pct
        decimal pkg_regular_cost
        decimal pkg_sale_cost
        decimal pkg_savings
        float priced_fraction
        float score
        json breakdown
    }
```

**Field notes:**
- **`STORES`** has one row in v1: the configured store.
- **`SYNC_RUNS`** groups everything produced by one sync. `status` is `running`, `succeeded` or `failed`. The API reads only the latest `succeeded` run for the configured `location_id`.
- **`RECIPE_INGREDIENTS`** is keyed by `(recipe_id, position)`. `position` is the line's order in the recipe, used to display ingredients in their original order. It's part of the key because the same ingredient can appear twice (butter for the crust and butter for the filling). `raw_line` keeps the original text for display, for debugging, and so lines can be re-parsed without downloading again.
- **`INGREDIENT_PRODUCTS`** holds the candidate products for each ingredient. At most one per ingredient is `selected`, enforced by a partial unique index. `confidence`, `method` and `confirmed` are described in §7.3.
- **`search_term`** is the text sent to Kroger. It defaults to the ingredient's name and can be changed when the name searches badly.
- **`RECIPE_COSTS`** stores both cost models (§7.5, §7.6). `priced_fraction` and `breakdown` are described in §7.5–7.6.

**Indexes:** `recipe_ingredients(ingredient_id)` (the inverted index), `recipe_costs(sync_id, score DESC)` and `sync_runs(location_id, status, finished_at DESC)` (to find the latest successful sync).

**Migrations:** SQLAlchemy 2.x models with Alembic migrations. SQLite locally, Postgres in production.

## 7. Core algorithms

### 7.1 Parsing ingredient lines
Each raw line is parsed with [`ingredient-parser-nlp`](https://github.com/strangetom/ingredient-parser) into **quantity, unit, name, preparation and comment**, with a confidence score. The library uses a trained sequence-labeling model (a CRF) rather than hand-written rules, because ingredient lines are written in too many ways for regular expressions to cover reliably.

| Input | Parsed |
|---|---|
| `1 1/2 pounds boneless chicken thighs` | 1.5 · lb · chicken thigh |
| `2 (15-ounce) cans black beans, rinsed` | 30 · oz · black beans (prep: rinsed) |
| `2–3 garlic cloves, minced` | 2.5 · each · garlic clove |
| `Salt and freshly ground pepper` | — · — · salt, black pepper → **staple** |

The library handles number formats, unit recognition and separating the name from preparation notes. Our code adds these rules:
- A range uses its midpoint. A nested package size multiplies out ("2 (15-ounce) cans" becomes 30 oz).
- A line with no quantity, or a name flagged `is_staple` (salt, pepper, water, cooking oil), is a **staple** and costs $0.
- Lines whose `parse_confidence` is below a threshold are treated as **unpriced** rather than costed with a bad number.
- The parsed name is mapped to a canonical ingredient by alias lookup, then fuzzy matching with [`rapidfuzz`](https://github.com/rapidfuzz/RapidFuzz). Names without a confident match stay unmapped.

#### Building the canonical ingredient list
A **canonical ingredient** is the one standard name (e.g. `chicken thigh`) that both recipe lines and Kroger products map to. Recipes and products never match each other directly; they meet at this table. Epicurious doesn't ship an ingredient list, so we build one in M2:

1. Run the parser over every recipe and collect the parsed names.
2. Count the distinct names and take the most frequent ones that together cover most ingredient lines.
3. Merge near-duplicates ("chicken thighs", "boneless chicken thighs") using rapidfuzz clustering plus manual curation. The variants become `ingredient_aliases`.
4. Assign each entry its `category`, `is_staple`, `density_g_per_ml` and `each_weight_g`.
5. Rarer names are fuzzy-matched to the list or left unmapped, which makes them **unpriced**.

The result is committed as `seed/canonical_ingredients.csv` (our own curated list, not dataset content).

### 7.2 Unit normalization
Recipes and stores often measure the same thing differently ("2 cups flour" vs. "$3.49 per 5 lb bag"), and a quantity can't be multiplied by a price until the units match. [`pint`](https://pint.readthedocs.io/) converts every quantity to one base unit per ingredient:
- **Weight:** grams
- **Volume:** ml, converted to grams with `density_g_per_ml` when the price is by weight. Example: 2 cups = 473 ml × 0.53 g/ml ≈ 251 g of flour; 251 g of a 2,268 g (5 lb) bag at $3.49 ≈ **$0.39**.
- **Count:** each, converted to grams with `each_weight_g` when needed. Example: 2 onions × 150 g = 300 g ≈ 0.66 lb at $0.99/lb ≈ **$0.65**.

Kroger package sizes arrive as text (`"1 gal"`, `"15 oz"`), so they are parsed into a quantity and unit and converted the same way.

If a conversion isn't possible (no density or each-weight, or a size that can't be parsed), the ingredient is marked **unpriced**. The system never makes up a number.

### 7.3 Matching ingredients to products
Each canonical ingredient needs one Kroger product to supply its price. This runs when an ingredient has no usable product, not on every sync:

1. **Search** Kroger for the ingredient's `search_term` at the configured store.
2. **Filter out** products with no regular price or no parseable size, and non-food products if the API returns categories.
3. **Normalize** product names: lowercase; singularize; remove the brand, sizes, units and marketing or descriptive words ("value pack", "fresh", "boneless").
4. **Score** each product from 0 to 100 with `rapidfuzz` `fuzz.token_sort_ratio`. Every word of the ingredient must be present, and extra words lower the score. `token_set_ratio` isn't used because it ignores extra words, so "milk" would fully match "milk chocolate".
5. **Threshold:** a score ≥ 90 is accepted automatically. 75–89 is accepted but flagged for review. Below 75 nothing is selected, and the ingredient goes to the **review queue** unpriced. These are starting values, tuned in M3 (§11).
6. **Select** one product from the best-scoring band (≥ 90 if there are any, otherwise 75–89): the one with the lowest **regular** price per base unit.

**Why the lowest regular price?** Choosing the lowest *sale* price would favor expensive brands with large discounts and overstate savings. The tradeoff is that sales on other brands are missed (§14).

**The selected product stays the same between syncs**, so savings reflect price changes rather than product changes. It is replaced only if an admin picks another product, or if an unconfirmed product stops returning a price. A confirmed product with no price goes to the review queue instead, and its ingredient uses the fallback price or is unpriced until resolved.

**`INGREDIENT_PRODUCTS` fields:**
- **`method`:** `fuzzy` or `manual`. Used for debugging and evaluation.
- **`confidence`:** 0–100. The rapidfuzz score for fuzzy matches; 100 for manual ones.
- **`confirmed`:** whether a human has checked the match. Re-running the matcher **never overwrites confirmed matches**, and confirmed matches double as evaluation labels (§11).

The **review queue** is every non-staple ingredient with no selected product, every unconfirmed selection with confidence below 90, and every confirmed product that no longer returns a price. It's sorted by how many recipes use the ingredient, so the most useful fixes come first.

### 7.4 Unit prices

```
on_sale              = promo_price is set and 0 < promo_price < regular_price
effective_price      = promo_price if on_sale, else regular_price
regular_unit_price   = regular_price   / package size in base units
effective_unit_price = effective_price / package size in base units
```

| `sold_by` | Package size |
|---|---|
| `unit` | The parsed `size_text` |
| `weight` | 1 lb, assuming the price is per pound (confirmed in M1, possibly using `regularPerUnitEstimate`, §4.2) |

### 7.5 Costing (amount used)
For each sync, every recipe with at least one ingredient on sale is costed:

```
cost_i(regular) = normalized_qty_i × regular_unit_price_i      (from Kroger or fallback)
cost_i(sale)    = normalized_qty_i × effective_unit_price_i    (promo price if on sale, else regular)

regular_cost    = Σ cost_i(regular)
sale_cost       = Σ cost_i(sale)
savings         = regular_cost − sale_cost
savings_pct     = savings / regular_cost
priced_fraction = (# non-staple ingredients with a price) / (# non-staple ingredients)
```

**`priced_fraction`** matters because unpriced ingredients are left out of the totals, which understates them. Example: 8 non-staple ingredients, 7 priced → 0.875. Recipes with `priced_fraction < 0.6` are hidden by default (this is configurable), and the UI shows coverage, e.g. "estimate covers 7 of 8 ingredients". Ingredients using a fallback price count as priced.

### 7.6 Checkout cost (whole packages)
The amount-used model treats leftovers as free, but a shopper has to buy whole packages. Checkout cost is therefore **always computed and always shown** next to the amount-used cost:

```
packages_i          = ceil(normalized_qty_i / pkg_size_i)
pkg_regular_cost    = Σ packages_i × regular_pkg_price_i
pkg_sale_cost       = Σ packages_i × effective_pkg_price_i   (= what you pay at checkout)
pkg_savings         = pkg_regular_cost − pkg_sale_cost
```

Package sizes come from the selected Kroger product, or from `fallback_prices`. Items sold by weight are rounded up to whole pounds. If the same ingredient appears on several lines of a recipe, its quantities are added together before rounding up.

Each `recipe_costs` row stores a **`breakdown`** JSON: a snapshot of the per-ingredient calculation, read directly by the recipe detail page. An excerpt:

```json
[
  { "raw_line": "1 1/2 pounds boneless chicken thighs", "ingredient": "chicken thigh",
    "qty": 680, "unit": "g", "regular_cost": 5.24, "sale_cost": 3.14,
    "packages": 2, "pkg_regular_price": 3.49, "pkg_sale_price": 2.09,
    "upc": "0000000000001", "product": "Boneless Skinless Chicken Thighs",
    "price_source": "kroger", "status": "on_sale" },
  { "raw_line": "1 cup shredded Mexican blend cheese", "ingredient": "mexican cheese blend",
    "qty": 113, "unit": "g", "regular_cost": 1.24, "sale_cost": 0.74,
    "packages": 1, "pkg_regular_price": 2.49, "pkg_sale_price": 1.49,
    "upc": "0000000000002", "product": "Shredded Mexican Blend Cheese",
    "price_source": "kroger", "status": "on_sale" },
  { "raw_line": "1 tsp sumac", "ingredient": "sumac", "status": "unpriced" },
  { "raw_line": "Salt to taste", "ingredient": "salt", "status": "staple" }
]
```

### 7.7 Ranking

```
score = α · minmax(savings) + β · savings_pct + γ · minmax(rating)
        default α = 0.5, β = 0.3, γ = 0.2   (configurable)
```

The default score uses **amount-used** savings. Shoppers can sort by `pkg_savings` (checkout savings) instead (§8, §9).

**`minmax()`** is min-max normalization: it rescales values to 0–1 so dollars, percentages and ratings can be combined, and so the weights mean what they say.

```
minmax(x) = (x − min) / (max − min)
```

- `min` and `max` are taken over the **eligible recipes for that sync**, so scores rank recipes within a sync and aren't comparable across days. If every value is the same, `minmax` returns 0.
- Values are first **capped at the 5th and 95th percentiles**, so one outlier (e.g. a $40 brisket saving) doesn't squash every other recipe toward 0.
- `savings_pct` is already 0–1, so it isn't rescaled.

Worked example: savings range $0.50–$12.50 and ratings 1.25–5. A recipe saving $6.50 (31%) rated 4.375 scores `0.5 × 0.50 + 0.3 × 0.31 + 0.2 × 0.83 ≈ 0.51`.

**Eligibility filters:**
- at least one **anchor** ingredient: on sale, not a staple, with a sale saving of at least $0.50 in this recipe
- `priced_fraction ≥ 0.6`
- unrated recipes (`rating = 0`) get the dataset median rating so they aren't buried

### 7.8 Performance
- The inverted index (`recipe_ingredients.ingredient_id`) limits costing to recipes that contain at least one on-sale ingredient.
- Results are precomputed once per sync, so serving a request is one indexed query.
- With about 20k recipes, a full recompute should finish in seconds.

## 8. API design

[FastAPI](https://fastapi.tiangolo.com/) with Pydantic models. FastAPI reads type hints to validate requests (e.g. `limit=abc` → 422) and serialize responses, and generates interactive OpenAPI docs at `/docs`. It runs on the uvicorn server.

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Liveness check (used by Render) |
| `GET` | `/store` | The configured store's name and address, and when prices were last updated |
| `GET` | `/recommendations` | Ranked recipes (see the query parameters below) |
| `GET` | `/recipes/{recipe_id}` | Recipe detail with the per-ingredient cost breakdown |
| `GET` | `/promotions` | Ingredients currently on sale, with their products and prices |
| `POST` | `/admin/sync` | Start a price sync. Returns `202`, or `409` if one is already running *(admin)* |
| `GET` | `/admin/sync-runs` | Recent syncs with status, counts and errors *(admin)* |
| `GET` | `/admin/product-matches/review` | Review queue *(admin)* |
| `GET` | `/admin/ingredients/{ingredient_id}/products?term=` | Search Kroger for candidate products *(admin)* |
| `PUT` | `/admin/ingredients/{ingredient_id}/product` | Select and confirm a product for an ingredient; applies from the next sync *(admin)* |
| `GET` / `PUT` | `/admin/fallback-prices` | View and edit fallback prices *(admin)* |

All shopper endpoints use the latest successful sync for the configured store.

**Recommendations query parameters:** `categories` (repeatable), `min_rating`, `max_cost`, `sort=score|savings|savings_pct|pkg_savings`, `limit` (default 20, max 100), `offset`.

**Example response:**

```json
{
  "store": "Kroger – Example Street",
  "prices_as_of": "2026-12-19T10:04:00Z",
  "total": 412,
  "items": [
    {
      "recipe_id": 1832,
      "title": "Chicken Fajitas",
      "rating": 4.375,
      "regular_cost": 15.40,
      "sale_cost": 11.42,
      "savings": 3.98,
      "savings_pct": 0.26,
      "pkg_regular_cost": 23.35,
      "pkg_sale_cost": 18.17,
      "pkg_savings": 5.18,
      "priced_fraction": 0.89,
      "on_sale": [
        { "ingredient": "chicken thigh", "price": "$2.09/lb (was $3.49)", "savings": 2.10 },
        { "ingredient": "bell pepper", "price": "$0.79 each (was $1.25)", "savings": 1.38 },
        { "ingredient": "mexican cheese blend", "price": "$1.49 (was $2.49)", "savings": 0.50 }
      ]
    }
  ]
}
```

**Admin auth (v1):** one admin API key, checked by a FastAPI dependency. Accounts and roles are out of scope. Kroger credentials stay on the server and are never sent to the browser.

## 9. Frontend

[React](https://react.dev/) + TypeScript, built with [Vite](https://vite.dev/):
- **React** builds the UI from reusable components (e.g. `RecipeCard`) and updates only what changes.
- **Vite** is the dev server (instant reloads on save) and the production bundler.
- **[TanStack Query](https://tanstack.com/query)** handles API calls: loading and error states, caching, refetching when filters change, and mutations for admin writes.
- **[React Router](https://reactrouter.com/)** maps URLs to pages. Filters and sort live in the URL, so views can be bookmarked and shared and the back button works.

| Page | Contents |
|---|---|
| **Recommendations** | The store's name and a **"Prices as of …"** time, with a warning if prices are more than 48 hours old. A grid of cards, each showing a **"$ saved · % saved"** badge, **"Recipe uses ~$X · At checkout ~$Y"**, the rating and on-sale ingredient chips. A filter sidebar (categories, minimum rating, maximum cost) and a sort control (Best value, $ saved, % saved, **Checkout savings**) |
| **Recipe detail** | Description, directions, nutrition, and a **cost table** per ingredient showing the matched Kroger product and the amount-used and checkout (whole packages) columns **side by side**, with totals for both. Unpriced, staple and fallback-priced ingredients are marked, and so is coverage ("covers 7 of 8 ingredients") |
| **Admin: sync status** | Recent syncs with their status, API calls used, priced / unpriced counts and errors, plus a **Sync now** button |
| **Admin: match review** | The queue of unmatched or uncertain ingredients, with a Kroger product search to choose the right product for each |
| **Admin: fallback prices** | An editable table of manual prices for ingredients Kroger doesn't return |

## 10. Engineering practices

### Repository layout
```
discount-recipes/
├── backend/
│   ├── app/          # FastAPI routers, schemas, dependencies
│   ├── etl/          # kagglehub download, cleaning, loading
│   ├── parsing/      # ingredient line parsing + unit normalization
│   ├── prices/       # PriceSource adapters, Kroger client, size parsing, find_store helper
│   ├── matching/     # ingredient-to-product matcher
│   ├── costing/      # costing + scoring engine
│   ├── sync/         # daily sync: prices → matches → costs
│   ├── db/           # SQLAlchemy models, Alembic migrations
│   ├── eval/         # evaluation scripts + label files (§11)
│   └── tests/        # pytest; fixtures/ holds handwritten recipes + sample products
├── frontend/
│   ├── src/
│   └── e2e/          # Playwright smoke test
├── data/             # gitignored: kagglehub cache (data/kagglehub), intermediate files
├── seed/             # canonical_ingredients.csv, fallback_prices.csv, densities.csv
├── docs/             # DESIGN.md
├── render.yaml       # Render blueprint (API, Postgres, static site, daily sync)
├── docker-compose.yml
├── .gitignore        # includes .env and data/
└── .env.example      # KAGGLEHUB_CACHE=data/kagglehub, KROGER_CLIENT_ID, KROGER_CLIENT_SECRET, KROGER_LOCATION_ID, PRICE_SOURCE, DATABASE_URL, ADMIN_API_KEY
```

The ETL entry point is `python -m backend.etl` (`--dataset-version <N>` overrides the pinned version 2), and the price sync is `python -m backend.sync`. `PRICE_SOURCE=kroger|fake` chooses the price source.

### Testing
- **Unit tests (pytest):** fast, isolated, table-driven (`@pytest.mark.parametrize`) tests:
  - **Ingredient parsing + unit conversion**, against a **golden set** of about 100 **handwritten** lines committed in `backend/tests/` (e.g. `"2 (15-ounce) cans"` → 850.5 g; `"salt to taste"` → staple). This is separate from the evaluation set in §11.
  - **Prices:** size text parsing, `sold_by` handling, and on-sale rules (promo null, zero, equal to or above regular → no sale).
  - **Matcher** filters, thresholds and product selection ("milk" doesn't match "milk chocolate"; the lowest regular unit price wins; confirmed matches aren't overwritten).
  - **Costing and scoring math** against hand-calculated answers: amount-used and checkout totals, `priced_fraction`, fallback prices and the `minmax` percentile cap.
- **Kroger client tests:** handwritten mock HTTP responses cover token refresh, retries, rate limiting, missing prices and the daily call budget. Tests never call the real API.
- **Sync tests:** a failed sync leaves the previous results visible, and a second sync can't start while one is running.
- **API tests:** `httpx.AsyncClient` against the app on a temporary SQLite DB loaded from the fixtures. They cover status codes (422 bad input, 401 missing admin key, 404 unknown recipe, 409 sync already running), filtering and sorting, and the 202 sync flow.
- **Frontend tests:** Vitest + Testing Library, with the API mocked (e.g. MSW). They cover card display (both costs, badges, unpriced markers), filters and sort, and the stale-price warning.
- **End-to-end smoke test (Playwright, added in M5):** one test against the real frontend and a backend using `FakePriceSource`, a fixture-seeded SQLite DB and a test admin key. It starts a sync, waits for it to finish, checks that recommendation cards with savings badges appear, and opens a recipe to check its cost table. It's the only test proving all the parts work together; there's deliberately just one, because browser tests are slower and more fragile.
- **Fixtures:** the handwritten recipes from §4.1 plus a sample set of products and prices, so every test can assert exact numbers.

### Code quality
- Python: `ruff` (lint and format) and `mypy --strict` on the backend packages.
- TypeScript: ESLint and Prettier, with `tsc --noEmit`.
- `pre-commit` hooks run all of the above.

### CI/CD
**GitHub Actions** runs on every push and pull request, using `.github/workflows/ci.yml`. It has three jobs:
1. **backend:** ruff → mypy → pytest with coverage
2. **frontend:** ESLint → tsc → Vitest → `vite build`
3. **e2e:** install Chromium → start the app → run Playwright → upload the trace if it fails

Branch protection on `main` requires all three to pass. CI never needs Kroger credentials.

### Deployment (Render)
Everything is hosted on [Render](https://render.com/), defined in a `render.yaml` blueprint and **set up in M1** (deploy early):
- **API:** a Render web service built from the backend's Dockerfile, with `/health` as its health check.
- **Database:** Render Postgres. Alembic migrations run on deploy.
- **Frontend:** a Render static site serving the `vite build` output, with an SPA rewrite rule (`/*` → `/index.html`) so React Router URLs work on refresh.
- **CORS:** the API allows the static site's origin.
- **Auto-deploy:** merges to `main` deploy automatically once CI passes.
- **ETL:** runs as a Render one-off job. It needs no Kaggle secrets.
- **Daily price sync:** a Render cron job runs `python -m backend.sync`, with the Kroger credentials stored as secrets. The API service has them too, for manual syncs and product search.
- **Free tier caveats:** the free web service sleeps when idle, so the first visit after a quiet period is slow to wake, and the free Postgres tier has limits. Cron jobs may not be free. Check current pricing; upgrading is a configuration change, not a code change.

Locally, `docker compose up` starts Postgres, the API and the frontend.

### Non-functional targets

| Metric | Target |
|---|---|
| Recommendations p95 latency (precomputed, service awake) | < 300 ms |
| Full ETL (download from cache → DB) | < 5 min |
| Daily price sync, including recompute | < 15 min |
| Recompute alone | < 30 s |
| Kroger Products API calls | < 2,000 per day |
| Backend test coverage (`pytest-cov`) | ≥ 80% on `parsing`, `matching`, `costing` |

## 11. Evaluation

The evaluations are one-off measurements of how well each part works on **real data**, run locally with scripts in `backend/eval/`. They're separate from the automated tests in §10: the **golden test set** is handwritten, committed and run in CI to catch regressions, while the **evaluation sets** below are drawn from real data to measure real-world accuracy.

| What | Milestone | You label / calculate | Metric | Target (v1) | Effort |
|---|---|---|---|---|---|
| Ingredient parsing | M2 | ~200 random real lines | Exact-match rate for quantity / unit / name | ≥ 90% / 90% / 85% | 3–4 h |
| Product matching | M3 | ~200 ingredients | Precision, coverage | ≥ 95%, ≥ 80% | 2–3 h |
| Cost estimates | M4 | ~10 recipes, priced on kroger.com | Mean absolute % error (amount-used and checkout) | ≤ 20% | 3–5 h |
| Ranking | M4 | Scenarios + a manual review | Tests pass; written review | Pass | 1 h / week |

### Ingredient parsing
- **Labels:** for about 200 lines sampled at random from the real dataset, write the expected quantity, unit and canonical name (or "staple").
- **License:** the label file stores only references and answers: `recipe_id, position, expected_qty, expected_unit, expected_name`. The script reads the raw text from the local download, so no dataset text is committed.
- **Output:** per-field exact-match rates, plus a list of misses showing what to fix. A shortcut is to pre-fill rows with the parser's output and correct them, but check each field deliberately.

### Product matching
- **Labels:** for the ~200 ingredients used by the most recipes, judge whether the product the matcher selected is acceptable, or note that the store has no suitable product. Labels store the ingredient, UPC and verdict. Every match resolved in the review queue is `confirmed` and becomes a label automatically.
- **Precision:** of the products selected automatically, how many were right. Low precision means wrong costs and recommendations.
- **Coverage:** of the ingredients the store does sell, how many got a correct product automatically. Low coverage means more unpriced ingredients and more manual review.
- **Using the results:** the numbers are used to tune the 75/90 thresholds. Raising a threshold usually raises precision and lowers coverage; the target favors precision, because a wrong match damages trust more than a missed one.

### Cost estimates
- **Calculation:** pick about 10 varied recipes (meat main, vegetarian, soup, baked good, salad). Using kroger.com prices for the configured store on the **same day** as the sync, fill in a spreadsheet per ingredient: product, price, package size, amount-used cost, packages to buy and checkout cost.
- **Output:** for each recipe, `|system − spreadsheet| / spreadsheet` for **both** totals, averaged over the recipes. Large errors usually trace back to one cause (a density, a package size, a bad match or a missing price), which becomes a fix.

### Ranking
1. **Automated (in CI, pass/fail):** scenario tests on the fixture data:
   - chicken thighs 50% off → chicken-thigh recipes are in the top 5
   - nothing on sale → no recommendations
   - promo equal to regular price → not treated as a sale
   - one extreme saving → other recipes still get spread-out scores

   A **golden-file test** also saves the expected top-10 list for the fixture prices. Any change to the ranking fails the test and shows the difference, which you either fix or accept by updating the file.
2. **Manual (judgment):** once a week, look at the top 20 and ask *would I cook these, and do the savings look believable?* Write down anything clearly wrong and why (e.g. "#7 boosted by a bad match: chicken thigh → chicken broth"). Each note usually becomes a fix or a corrected match. Summarize the results in the README (e.g. "17 of the top 20 sensible; 3 issues fixed").

## 12. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Ingredient lines lack reliable quantities | Low (was High) | **Checked in M1:** 91% of lines start with a quantity (§4.1). Lines that can't be parsed are marked unpriced, and `priced_fraction` shows the coverage |
| Kroger's terms restrict storing or publicly displaying prices | High | Read the Acceptable Use Policy in M1 before building on it; keep only two syncs; if public display isn't allowed, run the public demo on made-up prices from `FakePriceSource` |
| Kroger API data differs from the third-party docs, or prices and sizes are often missing | High | Test ~20 ingredients in M1; use fallback prices; the `PriceSource` interface allows another source |
| Kroger API down, changed or rate-limited | Medium | Serve the last successful sync with its "prices as of" time; retries with backoff; a daily call budget |
| Wrong product chosen for an ingredient | High | Conservative thresholds, the review queue, confirmed matches and the matching evaluation |
| Ingredient parsing errors | Medium | Confidence threshold, the golden test set, the parsing evaluation, and the unpriced fallback |
| Building the canonical ingredient list takes longer than expected | Medium | Start with the most frequent names; leave the rest unpriced; show coverage openly |
| Missing density, each-weight or package-size data | Medium | A small curated table to start; show `priced_fraction`; grow the table starting with the most common unpriced ingredients |
| Coupons, BOGO and multi-buy offers are missing from `promo` | Medium | State in the UI that savings cover promo prices only |
| Stale fallback prices | Low | Use them only when Kroger has no price; show `updated_at` on the admin page |
| Small (~20k) and old (2017) dataset | Low | Enough for v1; a second dataset is future work |
| Dataset license is "Unknown" | Medium | Download with kagglehub during the ETL; never commit dataset content (handwritten fixtures, reference-only evaluation labels); credit the source |
| Kaggle down, rate-limiting, or the dataset removed | Low | Pin the version and keep the in-project cache; once the ETL has run, the app depends only on the DB |
| Render free tier sleeps or limits change | Low | Acceptable for a demo; note it in the README; upgrading is a config change |
| Data quality (duplicates, nulls, outliers) | Low | A cleaning stage in the ETL that logs counts of dropped and capped records |

## 13. Milestones

| Milestone | Scope | Exit criteria |
|---|---|---|
| **M1: Foundation** | **Kroger API check** (register an app, read the Acceptable Use Policy, choose the store, test ~20 ingredients), repo scaffold, CI, Docker Compose, **hello-world deploy to Render** (API `/health` + placeholder frontend, auto-deploy on merge), ETL with the pinned kagglehub download into `data/kagglehub` and cleaning, handwritten test fixtures | §4.2 questions answered and this doc updated; **live URL**; `docker compose up` works; recipes in the DB; quantity assumption confirmed |
| **M2: Ingredient parsing** | Line parsing, unit normalization, **building the canonical ingredient list**, staples, density and each-weight tables, golden test set | Golden tests pass; parsing evaluation reported |
| **M3: Prices** | `PriceSource` + `KrogerApiSource` + `FakePriceSource`, size parsing, product matcher, review queue, sync runs, fallback prices | Matching evaluation reported; a full sync for the store succeeds within the call budget |
| **M4: Costing & API** | Amount-used and checkout costing, ranking, all API endpoints, daily scheduled sync | Recommendations endpoint returns explained results from real prices; cost and ranking evaluations reported |
| **M5: Frontend** | All pages, including both cost columns and the admin tools; **Playwright smoke test and the e2e CI job** | End-to-end demo with the sample data; e2e job green |
| **M6: Polish** | Polish the live demo, README with screenshots and the evaluation write-up | Public demo ready to share |

**Stretch:** multiple stores with a store picker; estimating servings from the recipe text to show cost per serving; a user pantry ("I already have X") that excludes owned ingredients from the cost; shopping-list export.

## 14. Open questions

1. Which store will be used? `KROGER_LOCATION_ID` is chosen in M1.
2. Do Kroger's terms allow storing prices and showing them on a public demo?
3. Should several products be tracked per ingredient, so sales on other brands count? That finds more savings but needs more API calls and a fair regular price to compare against.
4. Can servings be estimated from `desc` and `directions` reliably enough to show cost per serving?
5. Should the anchor-ingredient threshold ($0.50) and the ranking weights be exposed to users as an option?

## Appendix: Glossary

| Term | Meaning |
|---|---|
| **Canonical ingredient** | One standard name (e.g. `chicken thigh`) that both recipe lines and Kroger products map to |
| **Staple** | An ingredient assumed to be on hand (salt, pepper, water, oil); it costs $0 |
| **Anchor ingredient** | An ingredient on sale, not a staple, that saves meaningful money in a recipe |
| **On sale** | The product's `promo` price is above zero and below its `regular` price |
| **Selected product** | The one Kroger product used to price an ingredient |
| **Sync** | One refresh of prices and recipe costs for the configured store |
| **Fallback price** | A manually entered price, used only when Kroger has none |
| **Location ID** | Kroger's identifier for a store |
| **Priced fraction** | The share of a recipe's non-staple ingredients that have a price |
| **Amount-used cost** | Cost of only the quantities the recipe calls for |
| **Checkout cost** | Cost of buying whole packages of each ingredient |
| **Min-max normalization** | Rescaling values to 0–1: `(x − min) / (max − min)` |
| **Fixture** | A small, fixed data file used by tests (here, handwritten) |
| **Golden set / golden file** | Committed expected outputs that tests compare against to catch regressions |
| **Evaluation set** | Hand-labeled real data used to measure accuracy, run locally |
