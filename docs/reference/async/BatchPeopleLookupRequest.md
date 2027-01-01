# BatchPeopleLookupRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | **List[object]** | Up to 1,000 people, each &#x60;{email}&#x60;, &#x60;{linkedin_url}&#x60; or &#x60;{first_name, last_name, domain}&#x60; (extra known keys help the match). &#x60;crm_record_id&#x60;: This person&#39;s HubSpot contact id, or Salesforce contact or lead id, when you already have one. The CRM sync then updates that record instead of looking for the person or adding a new one. Ids from other CRMs aren&#39;t taken. | 
**fields** | **List[str]** | What to look up for each row. Every email or phone lookup also resolves the profile; &#x60;profile&#x60; alone looks up the profile only. | 
**quote_id** | **str** |  | [optional] 
**lead_list_id** | **str** |  | [optional] 
**records_only** | **bool** | Use your monthly records only, never credits, even with Premium sources on. Anyone our own data doesn&#39;t have comes back not found, and so does anyone past your records allowance. Holds 0 credits and skips the phone line type check. Columns set to run automatically on the list still run and charge as usual. Needs a plan with monthly records. A quote must be estimated with the same value. &#x60;fields&#x60; must include &#x60;email&#x60; or &#x60;phone&#x60;. | [optional] [default to False]
**match_domain** | **bool** | Only return a work email at the &#x60;domain&#x60; sent. An email at any other company, a newer or a former employer included, is skipped and never charged or counted as a record, and the search goes on to the next source. A sister domain (acme.de for acme.com) is another domain. Lookups by name and domain alone always work this way. Every row needs &#x60;domain&#x60;. | [optional] [default to False]

## Example

```python
from cleanlist_ai.aio.models.batch_people_lookup_request import BatchPeopleLookupRequest

# TODO update the JSON string below
json = "{}"
# create an instance of BatchPeopleLookupRequest from a JSON string
batch_people_lookup_request_instance = BatchPeopleLookupRequest.from_json(json)
# print the JSON string representation of the object
print(BatchPeopleLookupRequest.to_json())

# convert the object into a dict
batch_people_lookup_request_dict = batch_people_lookup_request_instance.to_dict()
# create an instance of BatchPeopleLookupRequest from a dict
batch_people_lookup_request_from_dict = BatchPeopleLookupRequest.from_dict(batch_people_lookup_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


