# Response200UpdateInboxThreadApiV2InboxThreadsThreadIdPatch


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The conversation&#39;s id. | 
**sequence_id** | **str** | The sequence it came from. | 
**name** | **str** | The lead&#39;s name. | 
**email** | **str** | The lead&#39;s email. | 
**channel** | **str** | How it is answered: email or linkedin. | 
**company** | **str** | The lead&#39;s company. | 
**subject** | **str** | The conversation&#39;s subject. | 
**text** | **str** | The latest message&#39;s text. | 
**last_message_at** | **str** |  | 
**needs_reply** | **bool** | True while the lead waits on a reply. | 
**label** | **str** |  | 
**messages** | **List[object]** | The conversation in order: {direction, body, at}, a reply&#39;s with its label. | 
**enrollment_id** | **str** |  | 
**mailbox_id** | **str** |  | 
**lead_id** | **str** |  | 
**sender_email** | **str** |  | 
**assignee_user_id** | **str** |  | 
**snoozed_until** | **str** |  | 
**archived_at** | **str** |  | 
**committed** | **bool** | Always false: nothing ran. | 
**action** | **str** | The action held back, e.g. tasks.complete or inbox.reply. | 
**preview** | [**ChangePreviewDetails**](ChangePreviewDetails.md) | What it would do. | 

## Example

```python
from cleanlist_ai.aio.models.response200_update_inbox_thread_api_v2_inbox_threads_thread_id_patch import Response200UpdateInboxThreadApiV2InboxThreadsThreadIdPatch

# TODO update the JSON string below
json = "{}"
# create an instance of Response200UpdateInboxThreadApiV2InboxThreadsThreadIdPatch from a JSON string
response200_update_inbox_thread_api_v2_inbox_threads_thread_id_patch_instance = Response200UpdateInboxThreadApiV2InboxThreadsThreadIdPatch.from_json(json)
# print the JSON string representation of the object
print(Response200UpdateInboxThreadApiV2InboxThreadsThreadIdPatch.to_json())

# convert the object into a dict
response200_update_inbox_thread_api_v2_inbox_threads_thread_id_patch_dict = response200_update_inbox_thread_api_v2_inbox_threads_thread_id_patch_instance.to_dict()
# create an instance of Response200UpdateInboxThreadApiV2InboxThreadsThreadIdPatch from a dict
response200_update_inbox_thread_api_v2_inbox_threads_thread_id_patch_from_dict = Response200UpdateInboxThreadApiV2InboxThreadsThreadIdPatch.from_dict(response200_update_inbox_thread_api_v2_inbox_threads_thread_id_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


