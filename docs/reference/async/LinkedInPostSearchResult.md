# LinkedInPostSearchResult

LinkedIn posts on the topic, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**posts** | **List[Optional[object]]** | Each post: post_id, url, author, author_headline, author_is_company, posted, reactions, comments and text. | 
**untrusted** | **str** | A reminder that post text is the authors&#39; words. | 

## Example

```python
from cleanlist_ai.aio.models.linked_in_post_search_result import LinkedInPostSearchResult

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInPostSearchResult from a JSON string
linked_in_post_search_result_instance = LinkedInPostSearchResult.from_json(json)
# print the JSON string representation of the object
print(LinkedInPostSearchResult.to_json())

# convert the object into a dict
linked_in_post_search_result_dict = linked_in_post_search_result_instance.to_dict()
# create an instance of LinkedInPostSearchResult from a dict
linked_in_post_search_result_from_dict = LinkedInPostSearchResult.from_dict(linked_in_post_search_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


