# JobChangeCheckResult

Where each person named works now, and what the reads cost.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**people** | **List[Optional[object]]** | Each person, in the order named: lead_id, company_on_file, title_on_file and the Job history step&#39;s outputs. | 
**count** | **int** | How many people were named. | 
**read** | **int** | How many had a LinkedIn URL to read. | 
**credits** | **float** | Credits charged. | 
**credits_refunded** | **float** | Credits held and given back. | 
**note** | **str** |  | [optional] 
**replayed** | **bool** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.job_change_check_result import JobChangeCheckResult

# TODO update the JSON string below
json = "{}"
# create an instance of JobChangeCheckResult from a JSON string
job_change_check_result_instance = JobChangeCheckResult.from_json(json)
# print the JSON string representation of the object
print(JobChangeCheckResult.to_json())

# convert the object into a dict
job_change_check_result_dict = job_change_check_result_instance.to_dict()
# create an instance of JobChangeCheckResult from a dict
job_change_check_result_from_dict = JobChangeCheckResult.from_dict(job_change_check_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


