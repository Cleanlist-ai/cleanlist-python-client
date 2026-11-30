# ChangePreview

The answer without ``commit: true`` when the change reaches outside Cleanlist: nothing was changed or sent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**committed** | **bool** | Always false: nothing ran. | 
**action** | **str** | The action held back, e.g. tasks.complete or inbox.reply. | 
**preview** | [**ChangePreviewDetails**](ChangePreviewDetails.md) | What it would do. | 

## Example

```python
from cleanlist_ai.aio.models.change_preview import ChangePreview

# TODO update the JSON string below
json = "{}"
# create an instance of ChangePreview from a JSON string
change_preview_instance = ChangePreview.from_json(json)
# print the JSON string representation of the object
print(ChangePreview.to_json())

# convert the object into a dict
change_preview_dict = change_preview_instance.to_dict()
# create an instance of ChangePreview from a dict
change_preview_from_dict = ChangePreview.from_dict(change_preview_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


