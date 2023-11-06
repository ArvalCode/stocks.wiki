# Mod/Objects

## User


    ### ::new (creates objects)
    ### ::change_username
    ### ::change_username
    ### ::change_username
    ### ::change_email
    ### ::change_password
    ### ::return_username
    ### ::return_password
    ### ::add_stockholding(stock, quantity, purchase_price) (Adds the stock holdings to the user portfolio)
    ### ::get_stock_holdings (Returns the vector that contains the portfolio)


## Stock
    {
    ::new(name, symbol, market_cap, share_price) (creates the object)
    }


## StockHolding
    {
    ::new(stock, quanitity, purchase_price) Object for storing into a vector in User object
    }

## User
    {
    ::new (creates objects)
    ::change_username (Updates the username)
    ::change_email (Updates the email)
    ::change_password (Updates the password)
    ::return_username (Returns the username)
    ::return_email (Returns the email)
    ::return_password (Returns the password)
    ::add_stockholding(stock, quantity, purchase_price) (Adds the stock holdings to the user portfolio)
    ::get_stock_holdings (Returns the vector that contains the portfolio)
    ::combine_stock_holdings (Combines stock holdings data)
    }

## Stock
    {
    ::new(name, symbol, market_cap, share_price) (creates the object)
    }

## StockHolding
    {
    ::new(stock, quantity, purchase_price) (Object for storing into a vector in User object)
    }

## CombinedStockHoldingData
    {
    ::total_quantity (Returns the total quantity of stock holdings)
    ::total_value (Returns the total value of stock holdings)
    ::total_cost (Returns the total cost of stock holdings)
    ::profit_margin (Returns the profit margin of stock holdings)
    }
