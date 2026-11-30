# ChangePreviewDetails

What a held-back change would do.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effect** | **str** | send: it can email or message a person; crm_write: it writes to the CRM. | 
**summary** | **str** | One sentence naming what the change would do. | 
**crm** | **str** |  | [optional] 
**to_email** | **str** |  | [optional] 
**from_email** | **str** |  | [optional] 
**subject** | **str** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.change_preview_details import ChangePreviewDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ChangePreviewDetails from a JSON string
change_preview_details_instance = ChangePreviewDetails.from_json(json)
# print the JSON string representation of the object
print(ChangePreviewDetails.to_json())

# convert the object into a dict
change_preview_details_dict = change_preview_details_instance.to_dict()
# create an instance of ChangePreviewDetails from a dict
change_preview_details_from_dict = ChangePreviewDetails.from_dict(change_preview_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


