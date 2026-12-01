# JobPostingsSearchResult

Job postings, newest first, and what they cost.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**postings** | **List[Optional[object]]** | The postings, as the hiring trigger reads them. | 
**count** | **int** | How many postings came back. | 
**asked** | **int** | The limit asked for. | 
**total_matching** | **int** |  | 
**posted_within_days** | **int** | How many days back it read. | 
**credits** | **float** | Credits charged. | 
**credits_refunded** | **float** | Credits held and given back. | 
**note** | **str** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.job_postings_search_result import JobPostingsSearchResult

# TODO update the JSON string below
json = "{}"
# create an instance of JobPostingsSearchResult from a JSON string
job_postings_search_result_instance = JobPostingsSearchResult.from_json(json)
# print the JSON string representation of the object
print(JobPostingsSearchResult.to_json())

# convert the object into a dict
job_postings_search_result_dict = job_postings_search_result_instance.to_dict()
# create an instance of JobPostingsSearchResult from a dict
job_postings_search_result_from_dict = JobPostingsSearchResult.from_dict(job_postings_search_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


