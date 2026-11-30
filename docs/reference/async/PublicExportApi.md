# cleanlist_ai.aio.PublicExportApi

All URIs are relative to *https://api.cleanlist.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**export_csv**](PublicExportApi.md#export_csv) | **POST** /api/v2/export/csv/signed-url | Export a list to CSV (signed URL)
[**export_json**](PublicExportApi.md#export_json) | **GET** /api/v2/export/json | Export a list as JSON


# **export_csv**
> ExportCsvResponse export_csv(export_csv_request)

Export a list to CSV (signed URL)

Export a Lead List to CSV and return a time-limited signed download URL.

Starts an export job over every row of the list (import rows not yet
enriched come first) and waits up to 20 seconds for it. When the file is
ready the response carries a SAS-signed `download_url` that expires 24
hours after generation (see `expires_at`). A bigger list answers HTTP 202
with `status: running` and a `job_id`: call again with that `job_id` to
get the link. Pass `columns` to control which fields, and their order,
are written, or omit it to use the default column set; set
`include_smart_agents=false` to skip any configured smart-agent result
columns. This export is free and does not consume credits.

**📖 Docs:** https://docs.cleanlist.ai/guides/exporting-data

**Required scope:** `export:read`

### Example

* Bearer Authentication (HTTPBearer):

```python
import cleanlist_ai.aio
from cleanlist_ai.aio.models.export_csv_request import ExportCsvRequest
from cleanlist_ai.aio.models.export_csv_response import ExportCsvResponse
from cleanlist_ai.aio.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.cleanlist.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = cleanlist_ai.aio.Configuration(
    host = "https://api.cleanlist.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = cleanlist_ai.aio.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with cleanlist_ai.aio.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = cleanlist_ai.aio.PublicExportApi(api_client)
    export_csv_request = cleanlist_ai.aio.ExportCsvRequest() # ExportCsvRequest | 

    try:
        # Export a list to CSV (signed URL)
        api_response = await api_instance.export_csv(export_csv_request)
        print("The response of PublicExportApi->export_csv:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicExportApi->export_csv: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **export_csv_request** | [**ExportCsvRequest**](ExportCsvRequest.md)|  | 

### Return type

[**ExportCsvResponse**](ExportCsvResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Request failed validation. |  -  |
**400** | Bad request. |  -  |
**401** | Authentication required or invalid. |  -  |
**403** | Permission denied or feature not enabled. |  -  |
**404** | Resource not found. |  -  |
**409** | Resource conflict. |  -  |
**429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
**500** | Internal error. |  -  |
**502** | Upstream provider error. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **export_json**
> ExportJsonResponse export_json(list_id, limit=limit, cursor=cursor, columns=columns)

Export a list as JSON

Export a Lead List as JSON rows returned inline in the response.

Returns a page of rows (default 100, max 500 per call) projected to the
same columns as the CSV export, in the same order (import rows not yet
enriched first, then leads), wrapped in the standard response envelope.
Use the opaque `cursor` from each response to fetch the next page; a
malformed cursor returns 400 rather than silently rewinding to page 0,
and a cursor whose ordering expired (15 minutes unused) returns 409.
This export is free and does not consume credits.

**📖 Docs:** https://docs.cleanlist.ai/guides/exporting-data

**Required scope:** `export:read`

### Example

* Bearer Authentication (HTTPBearer):

```python
import cleanlist_ai.aio
from cleanlist_ai.aio.models.export_json_response import ExportJsonResponse
from cleanlist_ai.aio.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.cleanlist.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = cleanlist_ai.aio.Configuration(
    host = "https://api.cleanlist.ai"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: HTTPBearer
configuration = cleanlist_ai.aio.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
async with cleanlist_ai.aio.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = cleanlist_ai.aio.PublicExportApi(api_client)
    list_id = 'list_id_example' # str | The lead list to export.
    limit = 100 # int | Rows per page, 1-500. (optional) (default to 100)
    cursor = 'cursor_example' # str | next_cursor from the previous page. (optional)
    columns = ['columns_example'] # List[str] | Columns to return, in order; default the CSV export's. (optional)

    try:
        # Export a list as JSON
        api_response = await api_instance.export_json(list_id, limit=limit, cursor=cursor, columns=columns)
        print("The response of PublicExportApi->export_json:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicExportApi->export_json: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **list_id** | **str**| The lead list to export. | 
 **limit** | **int**| Rows per page, 1-500. | [optional] [default to 100]
 **cursor** | **str**| next_cursor from the previous page. | [optional] 
 **columns** | [**List[str]**](str.md)| Columns to return, in order; default the CSV export&#39;s. | [optional] 

### Return type

[**ExportJsonResponse**](ExportJsonResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Request failed validation. |  -  |
**400** | Bad request. |  -  |
**401** | Authentication required or invalid. |  -  |
**403** | Permission denied or feature not enabled. |  -  |
**404** | Resource not found. |  -  |
**409** | Resource conflict. |  -  |
**429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
**500** | Internal error. |  -  |
**502** | Upstream provider error. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

