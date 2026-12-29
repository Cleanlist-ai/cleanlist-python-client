# CrmPossibleMatch

A CRM record that may be this person.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**record_id** | **str** | Id of the record in the CRM. | 
**object_type** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**company** | **str** |  | [optional] 
**record_url** | **str** |  | [optional] 
**why** | **str** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.crm_possible_match import CrmPossibleMatch

# TODO update the JSON string below
json = "{}"
# create an instance of CrmPossibleMatch from a JSON string
crm_possible_match_instance = CrmPossibleMatch.from_json(json)
# print the JSON string representation of the object
print(CrmPossibleMatch.to_json())

# convert the object into a dict
crm_possible_match_dict = crm_possible_match_instance.to_dict()
# create an instance of CrmPossibleMatch from a dict
crm_possible_match_from_dict = CrmPossibleMatch.from_dict(crm_possible_match_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


