# Sample State

``` js

{
  entities: {
    stocks: {
      1: {
        id: 1,
        ticker: 'GOOG'
      },
      2: {
        id: 2,
        ticker: 'JPM'
      },
      3: {
        id: 3,
        ticker: 'VZ'
      }
    },
    users: {
      7: {
        id: 7,
        buyingPower: 2000.00
      },
      39: {
        id: 39,
        buyingPower: 150.00
      }
    },
    portfolios: {
      1: {
        id: 1,
        userId: 7,
        stockId: 1, 
        numShares: 20
      },
      2: {
        id: 2,
        userId: 7,
        stockId: 3, 
        numShares: 13
      },
      3: {
        id: 3,
        userId: 39,
        stockId: 2, 
        numShares: 67
      }
    },
    watchlists: {
      1: {
        id: 1,
        userId: 39,
        stockId: 2
      },
      2: {
        id: 2,
        userId: 39,
        stockId: 3
      },
      3: {
        id: 3,
        userId: 7,
        stockId: 2
      },
      4: {
        id: 4,
        userId: 7,
        stockId: 1
      }
    },
    transactions: {
      1: {
        id: 1,
        userId: 39,
        stockId: 2, 
        stockDifference: -20, 
        transactionDate: 04/05/2018
      },
      2: {
        id: 2,
        userId: 39,
        stockId: 3, 
        stockDifference: 15, 
        transactionDate: 04/10/2018
      },
      3: {
        id: 3,
        userId: 39,
        stockId: 2, 
        stockDifference: 100, 
        transactionDate: 04/16/2018
      },
      4: {
        id: 4,
        userId: 7,
        stockId: 1, 
        stockDifference: -6, 
        transactionDate: 07/01/2018
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination", "Email not recognized"],
    stockForm: ["Number of stocks can not be blank", 
                "Number of stocks must be greater than 0",
                "Number of stocks sold can not exceed your total",
                "Total stock price bought can not exceed your buying power"]
  },
  session: { currentUserId: 39 }
}

```