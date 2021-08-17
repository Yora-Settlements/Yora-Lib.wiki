This page will document the functions provided in the Yora API library, including how to use then and what they return.

> Note: In all following examples the name ```yora_api``` will be used to refer to the created API object.
```python
import Yora
yora_api = Yora.API('API_TOKEN')
```
> Note: In all examples, error checking is also omitted for simplicity.

# Get Supported Currencies #
Gets a list of all supported currencies by ticker and contains important information about them.
information includes: 'name', 'min_deposit', 'wdr_fee', 'tx_fee', 'market', 'version', 'source_code', 'website', 'description'
> Note: 'source_code' only returns a link to the source code and not the code itself.
```python
currencies = yora_api.get_supported_currencies()
print(currencies[1]['GRC']['market'])
``` 

# Get User Balances #
Gets the balances of the users sorted by ticker. 
Information that can be accessed includes: 'balance', 'reserved', 'sum_aud'
```python
balances = yora_api.get_user_balances()
print(balances[1]['GRC']['balance'])
```

# Get Markets #
Gets information on all the markets that Yora supports by ticker.
Information includes: 'change', 'currency', 'market_id', 'price', 'price_max', 'price_min', 'vol'
```python
markets = yora_api.get_markets()
print(markets[1]['GRC']['price'])
```

# Get Order Book #
Gets current market orders for a specified market which can be entered as either a string or a market_id.
The user can either view all 'buy' or 'sell' orders, or specify an order by its order number.
The information that can be extracted includes: 'amount', and 'price'
```python
orders = yora_api.get_order_book('GRC/AUD')
print(orders[1]['buy']) #gets all buy orders
print(orders[1]['sell'][0]['price']) #gets the price of the first sell order
```

# Get Order History #
Gets the users order history of both open and closed orders. 
Information that can be accessed includes: "amount", "cleared", "direction", "filled", "market", "open", "price", "time_completed", "time_created", "trade_id", "trader"
```python
self_orders = yora_api.get_order_history()
print(self_orders[1]['open']) #gets all the users open orders
print(self_orders[1]['closed'][0]['amount]) #gets the first closed orders amount
```

# Trade #
Creates a new trade, parameters include the market, direction, amount, and price.
The market parameter can be entered as a string or market_id, and direction is specified by the provided enums `Yora.OrderType.BUY` or `Yora.OrderType.SELL`.
The function returns a dictionary containing the trade id and the transaction id.
```python
trade = yora_api.trade('GRC/AUD', Yora.OrderType.BUY, 100, 0.5)
print(trade[1]['trade_id'])
print(trade[1]['tx_id'])
```

# Simple Buy #
Provides a more simple interface for the trade() function, user only needs to specify a market and the amount of AUD to spend. The amount of cryptocurrency to receive is calculated and an order is placed to buy at the current market price.
```python
trade = yora_api.simple_buy('GRC/AUD', 50) #place an order to buy $50 worth of GRC at the current price
print(trade[1][trade_id])
print(trade[1][tx_id])
```

# Simple Sell #
Provides a more simple interface for the trade() function, user only needs to specify a market and the amount of cryptocurrency to sell. The sell is placed at the current market price.
```python
trade = yora_api.simple_sell('GRC/AUD', 100) #place an order to sell 100 GRC at the current price
print(trade[1][trade_id])
print(trade[1][tx_id])
```