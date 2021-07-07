## Overview

These are API status codes that inform the user what happened when an API endpoint was called. Anything other than OK means that the data returned may not reflect the correct information. 

The library includes an Enum type for these codes to make it easier to handle.

### Status code types:

* [Critical](https://github.com/Yora-Settlements/Yora-Lib/wiki/Yora-Status-Code#critical---catastrophic-system-failure)
* [Fail](https://github.com/Yora-Settlements/Yora-Lib/wiki/Yora-Status-Code#fail---system-failure-but-the-system-is-still-operational)
* [Error](https://github.com/Yora-Settlements/Yora-Lib/wiki/Yora-Status-Code#error---happens-occasionally)
* [Info](https://github.com/Yora-Settlements/Yora-Lib/wiki/Yora-Status-Code#info---happens-frequently-usually-an-error-with-parameters)

## CRITICAL - Catastrophic system failure  

| Code | Description |
| ---- | ----------- |
|1|  An unknown error occurred|

## FAIL - System failure but the system is still operational

| Code | Description |
| ---- | ----------- |
|10| You are not able to perform this action|
|11| The server failed to perform this action|   

## ERROR - Happens occasionally  

| Code | Description |
| ---- | ----------- |
|100| Wrong protocol|
|101| You have been rate limited|
|102| Correspondence required|
|103| Could not find the resource specified|
|104| The server prevented the action from occurring|
|105| The transaction failed to settle|
|106| You have insufficient funds to make that transfer|
|107| You must transact a larger amount|

## INFO - Happens frequently, usually an error with parameters

| Code | Description |
| ---- | ----------- |
|0| Ok|
|1001| Failed to authenticate|
|1002| The form is missing data|
|1003| The email provided is already taken|
|1004| This feature is unimplemented, try again later|
|1005| This feature is under maintenance, try again later|
|1006| Your account is locked|
|1007| You must verify your identity before proceeding|
|1008| The request was too large|
|1009| Failed to validate a transaction|
|1010| The RECAPTCHA failed, please try again|