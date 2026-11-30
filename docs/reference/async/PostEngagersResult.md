# PostEngagersResult

People engaging with matching posts, and what the posts cost.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**people** | **List[Optional[object]]** | Each person: names, title, company, linkedin_url, their engagement or comment, and the post&#39;s url, author, day and ids. | 
**count** | **int** | How many people came back. | 
**posts_scanned** | **int** | How many indexed posts were read. | 
**posts_with_engagers** | **int** | Posts that brought someone in. | 
**more** | **bool** | True when more people match than limit. | 
**coverage_note** | **str** | What the post index covers. | 
**untrusted** | **str** | A reminder that comments are the engagers&#39; words. | 
**credits_charged** | **float** | Credits charged. | 
**from_cache** | **bool** |  | [optional] 

## Example

```python
from cleanlist_ai.aio.models.post_engagers_result import PostEngagersResult

# TODO update the JSON string below
json = "{}"
# create an instance of PostEngagersResult from a JSON string
post_engagers_result_instance = PostEngagersResult.from_json(json)
# print the JSON string representation of the object
print(PostEngagersResult.to_json())

# convert the object into a dict
post_engagers_result_dict = post_engagers_result_instance.to_dict()
# create an instance of PostEngagersResult from a dict
post_engagers_result_from_dict = PostEngagersResult.from_dict(post_engagers_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


