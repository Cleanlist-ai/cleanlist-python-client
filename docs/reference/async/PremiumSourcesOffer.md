# PremiumSourcesOffer

What opens the paid providers a finished run skipped.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **str** | Why they won&#39;t run now: &#x60;turned_off&#x60; (the workspace has Premium sources off) or &#x60;monthly_cap&#x60; (what&#39;s left of the month&#39;s cap can&#39;t pay the lookup). | 
**credits_per_email** | **int** | Charged per email they find. | 
**credits_per_phone** | **int** | Charged per phone they find. | 
**enable_with** | **str** | The call that turns them on, or raises the cap. | 
**settings_url** | **str** | The same setting in the app. | 

## Example

```python
from cleanlist_ai.aio.models.premium_sources_offer import PremiumSourcesOffer

# TODO update the JSON string below
json = "{}"
# create an instance of PremiumSourcesOffer from a JSON string
premium_sources_offer_instance = PremiumSourcesOffer.from_json(json)
# print the JSON string representation of the object
print(PremiumSourcesOffer.to_json())

# convert the object into a dict
premium_sources_offer_dict = premium_sources_offer_instance.to_dict()
# create an instance of PremiumSourcesOffer from a dict
premium_sources_offer_from_dict = PremiumSourcesOffer.from_dict(premium_sources_offer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


