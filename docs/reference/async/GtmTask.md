# GtmTask

An Engage task, as the Tasks page reads it.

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

## Example

```python
from cleanlist_ai.aio.models.gtm_task import GtmTask

# TODO update the JSON string below
json = "{}"
# create an instance of GtmTask from a JSON string
gtm_task_instance = GtmTask.from_json(json)
# print the JSON string representation of the object
print(GtmTask.to_json())

# convert the object into a dict
gtm_task_dict = gtm_task_instance.to_dict()
# create an instance of GtmTask from a dict
gtm_task_from_dict = GtmTask.from_dict(gtm_task_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


