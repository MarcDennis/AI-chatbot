# Ram Vastar Bhandar

A runnable saree and suit **storefront demo**. Browse an illustrated collection, choose a size or drape, keep a shopping bag across visits, and complete a sample checkout backed by SQLite.

Products, prices, availability, and illustrations are demo data. Checkout records a sample cash-on-delivery receipt and updates local inventory. It does not collect payments, send messages, or dispatch orders. Use fictional details.

## Start the storefront

Requires Python 3.10 or later. From the root of this repository:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:8000>. Flask serves the website and API from the same address. There is no Node.js dependency, frontend build, or API key. Keep this demo on localhost; it does not include customer authentication, payment processing, or a production deployment setup.

### Try it

1. Browse **Sarees** or **Suits**, or search for a product name.
2. Open a product, choose an available variant, and add it to the bag. Refresh to see that the bag is restored.
3. Continue to checkout and place a demo order using fictional contact and address details.
4. Check the returned receipt. SQLite updates the selected variant's stock when the order is recorded.

## How it works

```text
catalog.json -> Flask product API -> filterable storefront and local bag
                                             |
                                   demo checkout request
                                             |
                            Flask validates stock and prices
                                             |
                        SQLite transaction: stock and receipt
```

| File | Role |
| --- | --- |
| `index.html`, `styles.css`, `storefront.js` | Storefront, collection filters, product options, bag, and checkout |
| `catalog.json`, `assets/` | Sample collection and illustrations |
| `app.py` | Same-origin Flask API, stock validation, pricing, and receipt creation |
| `tests/` | API and saved-bag regression tests |

- `GET /api/products` returns the sample catalogue with inventory for each variant.
- `POST /api/orders` validates the submitted bag, calculates prices on the server, updates stock, and records the receipt in one transaction. Repeating the same checkout ID and payload returns the original receipt.
- Sample delivery costs ₹99 below ₹3,000 and is free at or above ₹3,000.
- The database is created at `instance/store.sqlite3`. To try a clean catalogue without changing existing demo orders, start the app with a new path, for example `RAM_STORE_DB="$PWD/instance/fresh-demo.sqlite3" python app.py`.
- Receipt records omit plaintext checkout contact and address fields. The prototype retains a request fingerprint for safe retries; it is not designed for real customer data.

## Verify

Run the API suite from the repository root with the virtual environment active:

```bash
python -m unittest discover -s tests -v
```

For the optional Chromium regressions covering a saved bag while the catalogue is loading:

```bash
python -m pip install playwright
python -m playwright install chromium
RVB_TEST_BROWSER=1 python -m unittest discover -s tests -v
```

The illustrated hero responds to desktop pointer input. The layout adapts to small screens, and the page honors reduced-motion preferences.
