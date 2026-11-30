# JobChangesList

People the employment check found have left, newest check first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **str** | The first day read, YYYY-MM-DD. | 
**job_changes** | **List[Optional[object]]** | Each person: lead_id, list_id, list_name, name, email, linkedin_url, new_company, new_title, left_on, updated_email, confidence, evidence_url and checked_at. | 
**count** | **int** | How many people came back. | 
**more** | **bool** | True when more matched than limit. | 
**note** | **str** | Where these come from. | 

## Example

```python
from cleanlist_ai.aio.models.job_changes_list import JobChangesList

# TODO update the JSON string below
json = "{}"
# create an instance of JobChangesList from a JSON string
job_changes_list_instance = JobChangesList.from_json(json)
# print the JSON string representation of the object
print(JobChangesList.to_json())

# convert the object into a dict
job_changes_list_dict = job_changes_list_instance.to_dict()
# create an instance of JobChangesList from a dict
job_changes_list_from_dict = JobChangesList.from_dict(job_changes_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


