# cleanlist_ai.aio.PublicFoldersApi

All URIs are relative to *https://api.cleanlist.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_folder**](PublicFoldersApi.md#create_folder) | **POST** /api/v2/folders | Create a folder
[**delete_folder**](PublicFoldersApi.md#delete_folder) | **DELETE** /api/v2/folders/{folder_id} | Delete a folder
[**list_folders**](PublicFoldersApi.md#list_folders) | **GET** /api/v2/folders | List folders
[**update_folder**](PublicFoldersApi.md#update_folder) | **PATCH** /api/v2/folders/{folder_id} | Rename a folder


# **create_folder**
> FolderDetailResponse create_folder(create_folder_request)

Create a folder

Create a root-level folder for filing lead lists (see `folder_id` on
create_list / rename_list). Idempotent on name: an exact same-name folder
you already own (case-insensitive) is returned with `reused: true`
instead of a duplicate — MCP agents commonly fire the same create twice.
Free; requires the `lists:write` scope.

**📖 Docs:** https://docs.cleanlist.ai/api-reference/lead-lists · https://docs.cleanlist.ai/guides/managing-lists

**Required scope:** `lists:write`

### Example

* Bearer Authentication (HTTPBearer):

```python
import cleanlist_ai.aio
from cleanlist_ai.aio.models.create_folder_request import CreateFolderRequest
from cleanlist_ai.aio.models.folder_detail_response import FolderDetailResponse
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
    api_instance = cleanlist_ai.aio.PublicFoldersApi(api_client)
    create_folder_request = cleanlist_ai.aio.CreateFolderRequest() # CreateFolderRequest | 

    try:
        # Create a folder
        api_response = await api_instance.create_folder(create_folder_request)
        print("The response of PublicFoldersApi->create_folder:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicFoldersApi->create_folder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_folder_request** | [**CreateFolderRequest**](CreateFolderRequest.md)|  | 

### Return type

[**FolderDetailResponse**](FolderDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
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

# **delete_folder**
> DeleteFolderResponse delete_folder(folder_id, force=force)

Delete a folder

Delete a folder. Lists inside are unfiled (their `folder_id` becomes
null), never deleted; child folders are removed with it. A non-empty
folder returns 409 `folder_not_empty` with the list count unless
`force=true`, because unfiling affects every member's lists in it.
Organization members share folder access. Free; requires `lists:write`.

**📖 Docs:** https://docs.cleanlist.ai/api-reference/lead-lists · https://docs.cleanlist.ai/guides/managing-lists

**Required scope:** `lists:write`

### Example

* Bearer Authentication (HTTPBearer):

```python
import cleanlist_ai.aio
from cleanlist_ai.aio.models.delete_folder_response import DeleteFolderResponse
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
    api_instance = cleanlist_ai.aio.PublicFoldersApi(api_client)
    folder_id = 'folder_id_example' # str | The folder's id.
    force = False # bool | Delete even when the folder still holds lists. The lists are unfiled (moved to the root), never deleted. (optional) (default to False)

    try:
        # Delete a folder
        api_response = await api_instance.delete_folder(folder_id, force=force)
        print("The response of PublicFoldersApi->delete_folder:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicFoldersApi->delete_folder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **str**| The folder&#39;s id. | 
 **force** | **bool**| Delete even when the folder still holds lists. The lists are unfiled (moved to the root), never deleted. | [optional] [default to False]

### Return type

[**DeleteFolderResponse**](DeleteFolderResponse.md)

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

# **list_folders**
> FoldersPageResponse list_folders()

List folders

Return every folder in the credential's organization as a
flat list with a live per-folder list count. Folders are few, so there is
no paging; build the tree from `parent_id` if you need one. Free;
requires the `lists:read` scope.

**📖 Docs:** https://docs.cleanlist.ai/api-reference/lead-lists · https://docs.cleanlist.ai/guides/managing-lists

**Required scope:** `lists:read`

### Example

* Bearer Authentication (HTTPBearer):

```python
import cleanlist_ai.aio
from cleanlist_ai.aio.models.folders_page_response import FoldersPageResponse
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
    api_instance = cleanlist_ai.aio.PublicFoldersApi(api_client)

    try:
        # List folders
        api_response = await api_instance.list_folders()
        print("The response of PublicFoldersApi->list_folders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicFoldersApi->list_folders: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**FoldersPageResponse**](FoldersPageResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**400** | Bad request. |  -  |
**401** | Authentication required or invalid. |  -  |
**403** | Permission denied or feature not enabled. |  -  |
**404** | Resource not found. |  -  |
**409** | Resource conflict. |  -  |
**429** | Rate limited. Wait the seconds in the Retry-After header. |  * Retry-After - Seconds to wait before retrying. <br>  |
**500** | Internal error. |  -  |
**502** | Upstream provider error. |  -  |
**422** | Request failed validation. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_folder**
> FolderDetailResponse update_folder(folder_id, update_folder_request)

Rename a folder

Rename a folder. PATCH semantics: only the fields present change; an
empty body is a 422. Renaming to the current name is an idempotent 200
no-op. Organization members share folder access. Free; requires `lists:write`.

**📖 Docs:** https://docs.cleanlist.ai/api-reference/lead-lists · https://docs.cleanlist.ai/guides/managing-lists

**Required scope:** `lists:write`

### Example

* Bearer Authentication (HTTPBearer):

```python
import cleanlist_ai.aio
from cleanlist_ai.aio.models.folder_detail_response import FolderDetailResponse
from cleanlist_ai.aio.models.update_folder_request import UpdateFolderRequest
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
    api_instance = cleanlist_ai.aio.PublicFoldersApi(api_client)
    folder_id = 'folder_id_example' # str | The folder's id.
    update_folder_request = cleanlist_ai.aio.UpdateFolderRequest() # UpdateFolderRequest | 

    try:
        # Rename a folder
        api_response = await api_instance.update_folder(folder_id, update_folder_request)
        print("The response of PublicFoldersApi->update_folder:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicFoldersApi->update_folder: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | **str**| The folder&#39;s id. | 
 **update_folder_request** | [**UpdateFolderRequest**](UpdateFolderRequest.md)|  | 

### Return type

[**FolderDetailResponse**](FolderDetailResponse.md)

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

