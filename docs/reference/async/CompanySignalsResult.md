# CompanySignalsResult

The signals delivered at the accounts, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **str** | The first day read, YYYY-MM-DD. | 
**signals** | **List[Optional[object]]** | Each signal: signal_id, company, domain and the signal&#39;s own fields. | 
**count** | **int** | How many signals came back. | 
**credits** | **float** | Credits charged for units not paid before. | 
**note** | **str** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.company_signals_result import CompanySignalsResult

# TODO update the JSON string below
json = "{}"
# create an instance of CompanySignalsResult from a JSON string
company_signals_result_instance = CompanySignalsResult.from_json(json)
# print the JSON string representation of the object
print(CompanySignalsResult.to_json())

# convert the object into a dict
company_signals_result_dict = company_signals_result_instance.to_dict()
# create an instance of CompanySignalsResult from a dict
company_signals_result_from_dict = CompanySignalsResult.from_dict(company_signals_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


