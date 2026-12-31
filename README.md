# Postman Grocery Store API Tests

[![API tests](https://github.com/jarredeichorn-cmd/postman-grocery-api-tests/actions/workflows/api-tests.yml/badge.svg)](https://github.com/jarredeichorn-cmd/postman-grocery-api-tests/actions/workflows/api-tests.yml)

An API test suite built in Postman and run from the command line with Newman. It has **22 requests and 42 assertions** against the free [Simple Grocery Store API](https://simple-grocery-store-api.click).

The tests follow an online grocery order from start to finish: find an in-stock product, register a practice customer, build a cart, place an order, change its delivery comment, and delete it. A second group of tests checks that the API rejects missing or invalid credentials, unknown products, invalid categories, out-of-stock items, and empty carts, and that a cart is removed once it has been ordered.

Each run creates its own data, including a new API client, so no credentials or manual setup are needed. The last requests in the order flow delete the order and confirm it is gone.

## Coverage

### Happy Path

| # | Request | Endpoint | Auth | Expected status | Assertions | What it checks | Saves |
|---|---|---|---|---|---|---|---|
| 1 | Get API status | `GET /status` | None | 200 | 2 | API is available and reports `UP`. | — |
| 2 | List coffee products | `GET /products?category=coffee` | None | 200 | 3 | Every returned product is in the `coffee` category; at least one is in stock. | `productId` |
| 3 | Get product detail | `GET /products/{{productId}}` | None | 200 | 4 | Returns the selected product, with a price above 0 and positive stock. | — |
| 4 | Register API client | `POST /api-clients` | None | 201 | 2 | Returns a non-empty access token. | `accessToken` |
| 5 | Create cart | `POST /carts` | None | 201 | 2 | Returns a string cart ID. | `cartId` |
| 6 | Add item to cart | `POST /carts/{{cartId}}/items` | None | 201 | 2 | Reports the item as created. | `itemId` |
| 7 | Get cart | `GET /carts/{{cartId}}` | None | 200 | 4 | Cart contains exactly one item: the product added, with a default quantity of 1. | — |
| 8 | Create order | `POST /orders` | Bearer token | 201 | 2 | Reports the order as created. | `orderId` |
| 9 | Get order | `GET /orders/{{orderId}}` | Bearer token | 200 | 4 | Correct order ID, saved customer name, and the product from the cart. | — |
| 10 | Update order | `PATCH /orders/{{orderId}}` | Bearer token | 204 | 1 | Delivery comment update is accepted. | — |
| 11 | Confirm update | `GET /orders/{{orderId}}` | Bearer token | — | 1 | Reading the order again returns the saved comment. | — |
| 12 | Delete order | `DELETE /orders/{{orderId}}` | Bearer token | 204 | 1 | Order deletion is accepted. | — |
| 13 | Confirm deleted | `GET /orders/{{orderId}}` | Bearer token | 404 | 1 | The deleted order can no longer be retrieved. | — |

### Negative Tests

| # | Request | Endpoint | Auth | Expected status | Assertions | What it checks | Saves |
|---|---|---|---|---|---|---|---|
| 14 | N1. Order without a token | `POST /orders` | None | 401 | 2 | Error says the `Authorization` header is missing. | — |
| 15 | N2. Bad token | `GET /orders` | Invalid token | 401 | 2 | Error says the bearer token is invalid. | — |
| 16 | N3. Unknown product | `GET /products/999999` | None | 404 | 1 | A product that does not exist is not found. | — |
| 17 | N4. Invalid category | `GET /products?category=shoes` | None | 400 | 2 | Error lists valid categories, including `coffee`. | — |
| 18 | N5. Ordered cart is cleared | `GET /carts/{{cartId}}` | None | 404 | 1 | The cart from the earlier order no longer exists after checkout. | — |
| 19 | N6. Create empty cart (setup) | `POST /carts` | None | — | 0 | No assertions. Saves a new cart for N8 and N9. | `emptyCartId` |
| 20 | N7. Find an out-of-stock product (setup) | `GET /products?available=false` | None | — | 1 | The selected product is not in stock. | `oosProductId` |
| 21 | N8. Add out-of-stock item | `POST /carts/{{emptyCartId}}/items` | None | 400 | 2 | Error says the product is not in stock. | — |
| 22 | N9. Order an empty cart | `POST /orders` | Bearer token | 400 | 2 | Error says the cart is empty. | — |

Requests run in the order shown. The negative tests depend on the token and cart ID saved by the happy path, so run the whole collection rather than a single folder.

## Techniques shown

- **Environment variables.** The only value stored in the exported environment is `baseUrl`. Everything else is created during the run.
- **Chained requests.** Post-response scripts save the product, cart, item, and order IDs and the access token, and later requests reuse them.
- **Dynamic test data.** Each run registers a new client with Postman's built-in `{{$randomEmail}}`, because the API rejects an email address it has already seen.
- **Assertions on status codes, fields, and business rules.** Negative tests check both the error status and the error message, so a request rejected for the wrong reason still fails the test.
- **Read-back verification.** After updating and deleting the order, separate GET requests confirm the change actually took effect.
- **Negative tests.** Authentication failures, invalid input, missing resources, and business-rule violations.
- **Continuous integration.** Newman runs the same collection locally and in GitHub Actions.

## Run locally

Requires Node.js and npm.

```bash
git clone https://github.com/jarredeichorn-cmd/postman-grocery-api-tests.git
cd postman-grocery-api-tests
npm install -g newman newman-reporter-htmlextra

newman run collections/grocery-store-api-tests.postman_collection.json \
  -e environments/grocery-public.postman_environment.json \
  -r cli,htmlextra \
  --reporter-htmlextra-export newman/report.html
```

Open `newman/report.html` to see the HTML report. No API key is required.

To run it in Postman, import both files, select the **Grocery - Public** environment, and run the whole collection with the Collection Runner.

## Continuous integration

The [GitHub Actions workflow](.github/workflows/api-tests.yml) runs on every push and pull request, on manual request, and once a day at 13:00 UTC. The daily run detects changes or outages in the public practice API. Each run uploads its HTML report as the `api-test-report` artifact on the workflow run page, including when tests fail.

## Files

| Path | Contents |
|---|---|
| `collections/grocery-store-api-tests.postman_collection.json` | Postman collection (v2.1) |
| `environments/grocery-public.postman_environment.json` | Postman environment containing `baseUrl` |
| `.github/workflows/api-tests.yml` | CI workflow |

---

Author: Jarred Eichorn
