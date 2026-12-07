# CreditsBalanceResponse

The balance, and on an AppSumo deal when its monthly credits next refill and how many of the balance expire then, so an agent can plan spend around the refill.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**task_id** | **str** |  | [optional] 
**timestamp_ms** | **int** |  | [optional] 
**agent_instructions** | **str** |  | [optional] 
**usage** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**organization_id** | **str** | Organization whose credit wallet this balance belongs to. | 
**credits** | **int** | Current spendable credit balance for the organization (&#x60;organizations.credits_count&#x60;). Whole credits; never negative. | 
**monthly_credits** | **int** |  | [optional] 
**next_refill_at** | **datetime** |  | [optional] 
**credits_expiring_at_refill** | **int** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.credits_balance_response import CreditsBalanceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CreditsBalanceResponse from a JSON string
credits_balance_response_instance = CreditsBalanceResponse.from_json(json)
# print the JSON string representation of the object
print(CreditsBalanceResponse.to_json())

# convert the object into a dict
credits_balance_response_dict = credits_balance_response_instance.to_dict()
# create an instance of CreditsBalanceResponse from a dict
credits_balance_response_from_dict = CreditsBalanceResponse.from_dict(credits_balance_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


