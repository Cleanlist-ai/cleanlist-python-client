# CompaniesByTechnologyResult

Companies using the named technologies, and what they cost.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**companies** | **List[Optional[object]]** | Each company: company_id, name, domain, linkedin_url and technologies. | 
**count** | **int** | How many companies came back. | 
**more** | **bool** | True when more companies match than limit. | 
**credits_charged** | **float** | Credits charged. | 
**note** | **str** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.companies_by_technology_result import CompaniesByTechnologyResult

# TODO update the JSON string below
json = "{}"
# create an instance of CompaniesByTechnologyResult from a JSON string
companies_by_technology_result_instance = CompaniesByTechnologyResult.from_json(json)
# print the JSON string representation of the object
print(CompaniesByTechnologyResult.to_json())

# convert the object into a dict
companies_by_technology_result_dict = companies_by_technology_result_instance.to_dict()
# create an instance of CompaniesByTechnologyResult from a dict
companies_by_technology_result_from_dict = CompaniesByTechnologyResult.from_dict(companies_by_technology_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


