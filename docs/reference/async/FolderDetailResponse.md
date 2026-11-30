# FolderDetailResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**task_id** | **str** |  | [optional] 
**timestamp_ms** | **int** |  | [optional] 
**agent_instructions** | **str** |  | [optional] 
**usage** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**folder_id** | **str** |  | 
**name** | **str** |  | 
**parent_id** | **str** |  | [optional] 
**list_count** | **int** |  | 
**owned** | **bool** |  | 
**created_at** | **str** |  | [optional] 
**reused** | **bool** | True only when POST /folders returned a pre-existing same-name folder you own (idempotent reuse) instead of creating one. | [optional] [default to False]

## Example

```python
from cleanlist_ai.aio.models.folder_detail_response import FolderDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FolderDetailResponse from a JSON string
folder_detail_response_instance = FolderDetailResponse.from_json(json)
# print the JSON string representation of the object
print(FolderDetailResponse.to_json())

# convert the object into a dict
folder_detail_response_dict = folder_detail_response_instance.to_dict()
# create an instance of FolderDetailResponse from a dict
folder_detail_response_from_dict = FolderDetailResponse.from_dict(folder_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


