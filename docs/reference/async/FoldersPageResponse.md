# FoldersPageResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**task_id** | **str** |  | [optional] 
**timestamp_ms** | **int** |  | [optional] 
**agent_instructions** | **str** |  | [optional] 
**usage** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**folders** | [**List[FolderRecord]**](FolderRecord.md) | Every folder the caller can access (flat; no paging). | 
**total** | **int** | Number of folders returned. | 

## Example

```python
from cleanlist_ai.aio.models.folders_page_response import FoldersPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FoldersPageResponse from a JSON string
folders_page_response_instance = FoldersPageResponse.from_json(json)
# print the JSON string representation of the object
print(FoldersPageResponse.to_json())

# convert the object into a dict
folders_page_response_dict = folders_page_response_instance.to_dict()
# create an instance of FoldersPageResponse from a dict
folders_page_response_from_dict = FoldersPageResponse.from_dict(folders_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


