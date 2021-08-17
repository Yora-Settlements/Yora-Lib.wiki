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
markets[1]['GRC']['price']
```



