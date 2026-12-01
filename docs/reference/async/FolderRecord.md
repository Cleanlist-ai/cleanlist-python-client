# FolderRecord


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**folder_id** | **str** | Stable identifier of the folder. | 
**name** | **str** | Display name. | 
**parent_id** | **str** |  | [optional] 
**list_count** | **int** | Number of lead lists filed under this folder (all owners). | 
**owned** | **bool** | True when the caller created the folder (vs. an org peer). | 
**created_at** | **str** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.folder_record import FolderRecord

# TODO update the JSON string below
json = "{}"
# create an instance of FolderRecord from a JSON string
folder_record_instance = FolderRecord.from_json(json)
# print the JSON string representation of the object
print(FolderRecord.to_json())

# convert the object into a dict
folder_record_dict = folder_record_instance.to_dict()
# create an instance of FolderRecord from a dict
folder_record_from_dict = FolderRecord.from_dict(folder_record_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


