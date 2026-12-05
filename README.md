# ShopEZ e-commerce app

ShopEZ lets shoppers browse products, add items to a cart, check out, and view their order history. Admin pages support adding products and managing orders.

## Follow a checkout request

1. The [React checkout page](client/src/pages/Checkout.jsx) builds the order and calls `placeOrder`.
2. The [Axios client](client/src/services/api.js) posts the order to `/api/orders/place`.
3. The [Express routes](server/routes/orderRoutes.js) pass the request to the [order controller](server/controllers/orderController.js), which saves the order in MongoDB using [Mongoose](server/models/Schema.js).

## Run locally

Start a local MongoDB instance and set `MONGO_URI=mongodb://127.0.0.1:27017/shopez` in `server/.env`. Use local test data because the current server logs the connection URI on startup.

From the repository root, start the API:

```sh
cd server
npm ci
npm start
```

Open a second terminal at the repository root and start the client:

```sh
cd client
npm ci
npm run dev
```

Open `http://localhost:5173`. The client connects to `http://localhost:8000/api`.
