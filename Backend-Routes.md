# Backend Routes
## HTML
`GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET` `/api/users` - returns users settings
* `POST` `/api/users` - sign up
### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out
### `stocks`
* `GET` `/api/stock/:stockId` - returns stock ticker symbol
### `portfolio`
* `GET` `/api/portfolio/:userId` - return user's portfolio information
### `watchlist`
* `GET` `/api/watchlist/:userId` - return user's watchlist information
### `transactions`
* `GET` `/api/transactions/:userId` - return user's transaction history
### `externalAPI`
* `GET` `(external api call)` - returns stock data
* `GET` `(external api call)` - returns stock news
* `GET` `(external api call)` - returns general news