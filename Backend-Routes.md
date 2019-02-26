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
* `GET` `/api/stock/:stock_id` - returns stock ticker symbol
### `portfolio`
* `GET` `/api/portfolio/:user_id` - return user's portfolio information
* `POST` `/api/portfolio/` - add stocks and stock amount to portfolio via purchase
* `PATCH` `/api/portfolio/:user_id` - update stock amount
### `watchlist`
* `GET` `/api/watchlist/:user_id` - return user's watchlist information
* `POST` `/api/watchlist/` - add a stock to user watchlist
* `DELETE` `/api/watchlist/:id` - remove stock from user watchlist
### `transactions`
* `GET` `/api/transactions/:user_id` - return user's transaction history
* `POST` `/api/transactions/` - create a new transaction
### `externalAPI`
* `GET` `(external api call)` - returns stock data
* `GET` `(external api call)` - returns stock news
* `GET` `(external api call)` - returns general news