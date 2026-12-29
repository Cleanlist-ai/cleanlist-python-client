# CrmSyncRead

What the latest CRM sync did with this person.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** | &#x60;hubspot&#x60;, &#x60;salesforce&#x60;, ... | 
**outcome** | **str** | &#x60;updated&#x60;: their record was found. &#x60;created&#x60;: a new record was added. &#x60;held&#x60;: nothing was written, they may be in the CRM already; answer with POST /migrate/crm/match. &#x60;skipped&#x60; / &#x60;failed&#x60;: see &#x60;reason&#x60;. | 
**record_id** | **str** |  | [optional] 
**reason** | **str** |  | [optional] 
**possible_matches** | [**List[CrmPossibleMatch]**](CrmPossibleMatch.md) | On &#x60;held&#x60;: the records to choose from. | [optional] 
**synced_at** | **datetime** | When this sync ran. | 

## Example

```python
from cleanlist_ai.aio.models.crm_sync_read import CrmSyncRead

# TODO update the JSON string below
json = "{}"
# create an instance of CrmSyncRead from a JSON string
crm_sync_read_instance = CrmSyncRead.from_json(json)
# print the JSON string representation of the object
print(CrmSyncRead.to_json())

# convert the object into a dict
crm_sync_read_dict = crm_sync_read_instance.to_dict()
# create an instance of CrmSyncRead from a dict
crm_sync_read_from_dict = CrmSyncRead.from_dict(crm_sync_read_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


