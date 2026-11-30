# Response200UpdateGtmTaskApiV2GtmTasksTaskIdPatch


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The task&#39;s id. | 
**sequence_id** | **str** |  | 
**crm** | **str** |  | 
**enrollment_id** | **str** |  | 
**lead_id** | **str** |  | 
**name** | **str** | The task&#39;s name. | 
**person** | **str** | The person&#39;s name. | 
**company** | **str** | The person&#39;s company. | 
**email** | **str** | The person&#39;s email. | 
**type** | **str** | Call, Manual or Reply. | 
**status** | **str** | open, completed or expired. | 
**priority** | **str** | High, Medium or Low. | 
**due_date** | **str** |  | 
**time24** | **str** |  | 
**assignee_user_id** | **str** |  | 
**outcome** | **str** | The call outcome, once completed. | 
**notes** | **str** | Notes saved on the task. | 
**completed_at** | **str** |  | 
**created_at** | **str** |  | 
**blocked_reason** | **str** | Why it can&#39;t be worked now; empty if it can. | 
**actionable** | **bool** | True when nothing blocks the task. | 
**thread_id** | **str** |  | 
**committed** | **bool** | Always false: nothing ran. | 
**action** | **str** | The action held back, e.g. tasks.complete or inbox.reply. | 
**preview** | [**ChangePreviewDetails**](ChangePreviewDetails.md) | What it would do. | 

## Example

```python
from cleanlist_ai.aio.models.response200_update_gtm_task_api_v2_gtm_tasks_task_id_patch import Response200UpdateGtmTaskApiV2GtmTasksTaskIdPatch

# TODO update the JSON string below
json = "{}"
# create an instance of Response200UpdateGtmTaskApiV2GtmTasksTaskIdPatch from a JSON string
response200_update_gtm_task_api_v2_gtm_tasks_task_id_patch_instance = Response200UpdateGtmTaskApiV2GtmTasksTaskIdPatch.from_json(json)
# print the JSON string representation of the object
print(Response200UpdateGtmTaskApiV2GtmTasksTaskIdPatch.to_json())

# convert the object into a dict
response200_update_gtm_task_api_v2_gtm_tasks_task_id_patch_dict = response200_update_gtm_task_api_v2_gtm_tasks_task_id_patch_instance.to_dict()
# create an instance of Response200UpdateGtmTaskApiV2GtmTasksTaskIdPatch from a dict
response200_update_gtm_task_api_v2_gtm_tasks_task_id_patch_from_dict = Response200UpdateGtmTaskApiV2GtmTasksTaskIdPatch.from_dict(response200_update_gtm_task_api_v2_gtm_tasks_task_id_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


