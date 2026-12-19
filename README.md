# Express authentication practice

This starter separates the [Express application](./server/app/app.js) from the [HTTP listener](./server/server.js). It currently starts a server on port 3000. No authentication endpoints are registered yet.

## Run locally

```sh
cd server
npm ci
node server.js
```

A request to `http://localhost:3000/` returns 404 until a route is registered. The [LifeReminder project](https://github.com/sunilnaginbhai/LifeReminder) contains a more complete authentication example.
