# CsvImportRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**csv_content_base64** | **str** | Full CSV file body, base64-encoded. UTF-8 (with or without BOM). Up to 10 MB of raw CSV and 20,000 rows per call. Above 10 MB the endpoint returns 413; rows past 20,000 are skipped with reason &#x60;row_cap_exceeded&#x60;. An agent sending the file in a tool call may need smaller chunks to stay within its own output limit. | 
**column_mapping** | **Dict[str, Optional[str]]** | { canonical_field: csv_header_name }. The MCP agent reads the CSV header line and supplies the mapping; the server never guesses. CSV columns not mapped are dropped. Mapping a field that isn&#39;t in the CSV header returns 400 missing_column with the bad header name in &#x60;details&#x60;. | 
**dispatch_enrichment** | **bool** | When True (default), the import dispatches a BulkEnrichmentWorkflow immediately after the RawPeople rows land. When False, rows land as RawPerson(status&#x3D;pending) and the caller dispatches enrichment separately via enrich_list. | [optional] [default to True]
**enrichment_type** | **str** |  | [optional] 
**phone_waterfall** | **str** |  | [optional] 
**records_only** | **bool** | Use your monthly records only, never credits, even with Premium sources on. Anyone our own data doesn&#39;t have comes back not found, and so does anyone past your records allowance. Holds 0 credits and skips the phone line type check. Columns set to run automatically on the list still run and charge as usual. Needs a plan with monthly records. A quote must be estimated with the same value. | [optional] [default to False]
**quote_id** | **str** |  | [optional] 
**idempotency_key** | **str** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.csv_import_request import CsvImportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CsvImportRequest from a JSON string
csv_import_request_instance = CsvImportRequest.from_json(json)
# print the JSON string representation of the object
print(CsvImportRequest.to_json())

# convert the object into a dict
csv_import_request_dict = csv_import_request_instance.to_dict()
# create an instance of CsvImportRequest from a dict
csv_import_request_from_dict = CsvImportRequest.from_dict(csv_import_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


