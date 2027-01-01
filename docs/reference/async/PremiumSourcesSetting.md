# PremiumSourcesSetting

Premium sources: the paid providers an enrichment asks for what CluGTM data doesn't have.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**task_id** | **str** |  | [optional] 
**timestamp_ms** | **int** |  | [optional] 
**agent_instructions** | **str** |  | [optional] 
**usage** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**available** | **bool** | Whether this workspace&#39;s plan has the setting. False: the paid providers run on credits already, and the rest is null. | 
**enabled** | **bool** |  | [optional] 
**monthly_cap** | **int** |  | [optional] 
**spent_this_month** | **int** |  | [optional] 
**resets_at** | **datetime** |  | [optional] 
**credits_per_email** | **int** | Charged per email they find. | 
**credits_per_phone** | **int** | Charged per phone they find. | 

## Example

```python
from cleanlist_ai.aio.models.premium_sources_setting import PremiumSourcesSetting

# TODO update the JSON string below
json = "{}"
# create an instance of PremiumSourcesSetting from a JSON string
premium_sources_setting_instance = PremiumSourcesSetting.from_json(json)
# print the JSON string representation of the object
print(PremiumSourcesSetting.to_json())

# convert the object into a dict
premium_sources_setting_dict = premium_sources_setting_instance.to_dict()
# create an instance of PremiumSourcesSetting from a dict
premium_sources_setting_from_dict = PremiumSourcesSetting.from_dict(premium_sources_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


