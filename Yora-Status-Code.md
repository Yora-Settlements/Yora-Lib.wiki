## Overview

These are API status codes that inform the user what happened when an API endpoint was called. Anything other than OK means that the data returned may not reflect the correct information. 

The library includes an Enum type for these codes to make it easier to handle.
```python
Yora.StatusCode.INSUFFICIENT_FUNDS.value # 106
```

### Status code types:

* [Critical](https://github.com/Yora-Settlements/Yora-Lib/wiki/Yora-Status-Code#critical---catastrophic-system-failure)
* [Fail](https://github.com/Yora-Settlements/Yora-Lib/wiki/Yora-Status-Code#fail---system-failure-but-the-system-is-still-operational)
* [Error](https://github.com/Yora-Settlements/Yora-Lib/wiki/Yora-Status-Code#error---happens-occasionally)
* [Info](https://github.com/Yora-Settlements/Yora-Lib/wiki/Yora-Status-Code#info---happens-frequently-usually-an-error-with-parameters)

## CRITICAL - Catastrophic system failure  


| Code | Enum | Description |
| ---- | ---- | ----------- |
|1|UNKNOWN_ERROR| An unknown error occurred|

## FAIL - System failure but the system is still operational

| Code | Enum | Description |
| ---- | ---- | ----------- |
|10|INVALID_ACTION| You are not able to perform this action|
|11|ACTION_FAILED| The server failed to perform this action|   

## ERROR - Happens occasionally  

| Code | Enum | Description |
| ---- | ---- | ----------- |
|100|WRONG_PROTOCOL| Wrong protocol|
|101|RATE_LIMIT| You have been rate limited|
|102|CORRESPONDENCE_REQUIRED| Correspondence required|
|103|RESOURCE_NOT_FOUND| Could not find the resource specified|
|104|NOT_IMPLEMENTED| The server prevented the action from occurring|
|105|TRANSACTION_DID_NOT_SETTLE| The transaction failed to settle|
|106|INSUFFICIENT_FUNDS| You have insufficient funds to make that transfer|
|107|AMOUNT_TO_SMALL| You must transact a larger amount|

## INFO - Happens frequently, usually an error with parameters

| Code | Enum | Description |
| ---- | ---- | ----------- |
|0|OK| Successful response|
|1001|AUTHENTICATION_ERROR| Failed to authenticate|
|1002|MISSING_DATA| The form is missing data|
|1003|EMAIL_TAKEN| The email provided is already taken|
|1004|NOT_IMPLEMENTED| This feature is unimplemented, try again later|
|1005|MAINTENANCE| This feature is under maintenance, try again later|
|1006|ACCOUNT_LOCKED| Your account is locked|
|1007|IDENTITY_NOT_VERIFIED| You must verify your identity before proceeding|
|1008|REQUEST_TOO_LARGE| The request was too large|
|1009|INVALID_TRANSACTION| Failed to validate a transaction|
|1010|RECAPTCHA_ERROR| The RECAPTCHA failed, please try again|