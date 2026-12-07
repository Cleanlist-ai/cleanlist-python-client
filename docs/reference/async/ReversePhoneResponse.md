# ReversePhoneResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | imported | no_match | already_in_list | 
**lead_id** | **str** |  | [optional] 
**linkedin_url** | **str** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.reverse_phone_response import ReversePhoneResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ReversePhoneResponse from a JSON string
reverse_phone_response_instance = ReversePhoneResponse.from_json(json)
# print the JSON string representation of the object
print(ReversePhoneResponse.to_json())

# convert the object into a dict
reverse_phone_response_dict = reverse_phone_response_instance.to_dict()
# create an instance of ReversePhoneResponse from a dict
reverse_phone_response_from_dict = ReversePhoneResponse.from_dict(reverse_phone_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


