# InboxThread

An Inbox conversation, as the Inbox reads it.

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
**messages** | **List[Optional[object]]** | The conversation in order: {direction, body, at}, a reply&#39;s with its label. | 
**enrollment_id** | **str** |  | 
**mailbox_id** | **str** |  | 
**lead_id** | **str** |  | 
**sender_email** | **str** |  | 
**assignee_user_id** | **str** |  | 
**snoozed_until** | **str** |  | 
**archived_at** | **str** |  | 

## Example

```python
from cleanlist_ai.aio.models.inbox_thread import InboxThread

# TODO update the JSON string below
json = "{}"
# create an instance of InboxThread from a JSON string
inbox_thread_instance = InboxThread.from_json(json)
# print the JSON string representation of the object
print(InboxThread.to_json())

# convert the object into a dict
inbox_thread_dict = inbox_thread_instance.to_dict()
# create an instance of InboxThread from a dict
inbox_thread_from_dict = InboxThread.from_dict(inbox_thread_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


