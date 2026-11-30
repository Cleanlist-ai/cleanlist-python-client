# WebhookDelivery

One delivery attempt. The v1 route's ``PublicWebhookDeliveryResponse``, restated for the doc: ``public_api`` imports this package while it loads, so it can't be imported here.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The delivery attempt&#39;s id. | 
**webhook_id** | **str** | The subscription the event went to. | 
**workflow_id** | **str** | The run or event id the delivery is for. | 
**event_type** | **str** | The event delivered. | 
**attempt_number** | **int** | 1 for the first try, then each retry. | 
**status** | **str** | delivered or failed. | 
**response_status_code** | **int** |  | [optional] 
**error_message** | **str** |  | [optional] 
**duration_ms** | **int** |  | [optional] 
**created_at** | **datetime** | When the attempt was made. | 

## Example

```python
from cleanlist_ai.aio.models.webhook_delivery import WebhookDelivery

# TODO update the JSON string below
json = "{}"
# create an instance of WebhookDelivery from a JSON string
webhook_delivery_instance = WebhookDelivery.from_json(json)
# print the JSON string representation of the object
print(WebhookDelivery.to_json())

# convert the object into a dict
webhook_delivery_dict = webhook_delivery_instance.to_dict()
# create an instance of WebhookDelivery from a dict
webhook_delivery_from_dict = WebhookDelivery.from_dict(webhook_delivery_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


