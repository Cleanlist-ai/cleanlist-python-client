# ReversePhoneRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**phone** | **str** | The phone number. One without a country code reads as US. | 
**lead_list_id** | **str** | The list the matched lead lands in. | 

## Example

```python
from cleanlist_ai.aio.models.reverse_phone_request import ReversePhoneRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReversePhoneRequest from a JSON string
reverse_phone_request_instance = ReversePhoneRequest.from_json(json)
# print the JSON string representation of the object
print(ReversePhoneRequest.to_json())

# convert the object into a dict
reverse_phone_request_dict = reverse_phone_request_instance.to_dict()
# create an instance of ReversePhoneRequest from a dict
reverse_phone_request_from_dict = ReversePhoneRequest.from_dict(reverse_phone_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


