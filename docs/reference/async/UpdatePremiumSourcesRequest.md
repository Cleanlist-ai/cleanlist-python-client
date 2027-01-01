# UpdatePremiumSourcesRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | True turns Premium sources on for the whole workspace. | 
**monthly_cap** | **int** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.update_premium_sources_request import UpdatePremiumSourcesRequest

# TODO update the JSON string below
json = "{}"
# create an instance of UpdatePremiumSourcesRequest from a JSON string
update_premium_sources_request_instance = UpdatePremiumSourcesRequest.from_json(json)
# print the JSON string representation of the object
print(UpdatePremiumSourcesRequest.to_json())

# convert the object into a dict
update_premium_sources_request_dict = update_premium_sources_request_instance.to_dict()
# create an instance of UpdatePremiumSourcesRequest from a dict
update_premium_sources_request_from_dict = UpdatePremiumSourcesRequest.from_dict(update_premium_sources_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


