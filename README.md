# SurrealDB Fastify Demo

A coffee shop orders API built with Node.js, [Fastify](https://fastify.dev/) and [SurrealDB](https://surrealdb.com/). It's the companion code for my post [Meet SurrealDB: The Multi-Tool Database Your Node.js App Needs](https://reverentgeek.com/meet-surrealdb-nodejs/), which explains what SurrealDB is and how to get started with it.

## What's inside

| Path | What it does |
| --- | --- |
| `src/index.js` | Starts Fastify and registers the SurrealDB plugin and the orders routes |
| `src/plugins/surreal.js` | A Fastify plugin that connects to SurrealDB and shares the connection as `fastify.db` |
| `src/routes/orders.js` | The orders API |
| `src/data/db.js` | Connects to SurrealDB and selects the namespace and database |
| `src/test.js` | A standalone script that adds sample coffee orders and queries them with SurrealQL |

The API lives under `/api/order`:

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/api/order` | Lists all orders |
| `GET` | `/api/order/:id` | Gets one order |
| `POST` | `/api/order` | Creates an order from `customerName`, `drink`, `size`, `extras` and `price` (new orders start as `pending`) |
| `PUT` | `/api/order/:id` | Updates the fields you send, including `status` |
| `DELETE` | `/api/order/:id` | Deletes an order |

## Running it

You'll need Node.js 22 or newer and a SurrealDB instance, either [running locally](https://surrealdb.com/docs/surrealdb/installation) or in [Surreal Cloud](https://surrealdb.com/cloud).

1. Install the dependencies:

   ```sh
   npm install
   ```

2. Copy `.env.sample` to `.env` and fill in your SurrealDB connection:

   | Variable | Default | What it is |
   | --- | --- | --- |
   | `SURREAL_URL` | `http://127.0.0.1:8000/rpc` | Your SurrealDB endpoint |
   | `SURREAL_NAMESPACE` | `test` | The namespace to use |
   | `SURREAL_DATABASE` | `test` | The database to use |
   | `SURREAL_USER`, `SURREAL_PASS` | none | Your SurrealDB credentials |
   | `PORT` | `3000` | The API's port (the sample file sets `8080`) |

3. Add some sample orders (Sarah's oat milk latte, Marcus's cold brew, and friends):

   ```sh
   node src/test.js
   ```

4. Start the API. It restarts when you change a file in `src/`:

   ```sh
   npm run dev
   ```

5. Ask it for the orders:

   ```sh
   curl http://localhost:8080/api/order
   ```

## Status

Finished. It was built in early 2025 with the `surrealdb` 1.x JavaScript SDK. SurrealDB moves quickly, so check the [JavaScript SDK docs](https://surrealdb.com/docs/sdk/javascript) if something has changed.
