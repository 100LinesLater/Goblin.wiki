# Frontend Routes

Our components are organized as follows:

* `Root`
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
   * `Splash` (while not logged in)
   * `UserDashboard` (for logged in users)
      * `PortfolioComponent`
      * `WatchlistComponent`
      * `PortfolioChartComponent`
      * `NewsfeedComponent`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/stocks/:stock`
   * `StockChartComponent`
   * `StockDetailsComponent`
   * `BuySellComponent`
      * `BuySellForm`
   * `StockNewsfeedComponent`
   * For stocks in portfolio:
      * `EquityComponent`
      * `AverageCostComponent`
* `/account`
   * `AccountDetailsComponent`
* `/account/history`
   * `TransactionHistoryComponent`
* `/account/banking`
   * `FictionalBankComponent`
* `/account/settings`
   * `SettingsComponent`
      * `UserDetailsForm`