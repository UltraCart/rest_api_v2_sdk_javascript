# UltraCartRestApiV2.SfvbLibraryEntryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cjson** | **String** | The fragment, one widget and its children.  Not a whole container. | [optional] 
**description** | **String** | What the fragment is for, at most 1024 characters. | [optional] 
**external_key** | **String** | Your own key for this entry in another system, such as a Figma component id.  At most 200 characters and unique among the entries you own.  Only your own account sees it.  On an update, leave this out to keep the stored key and send an empty string to clear it. | [optional] 
**labels** | **[String]** | Your own labels, such as a project or funnel name.  At most 10, each at most 50 characters.  Only your own account sees them, and publishing never includes them.  On an update, leave this out to keep the stored labels and send an empty list to clear them. | [optional] 
**name** | **String** | Entry name, at most 100 characters. | [optional] 
**parameters** | [**[SfvbLibraryParameter]**](SfvbLibraryParameter.md) | Named values the fragment expects its installer to supply. | [optional] 
**screenshot** | [**SfvbLibraryScreenshotRequest**](SfvbLibraryScreenshotRequest.md) |  | [optional] 
**share_with_account** | **Boolean** | True to let the other users on this merchant account see the published revision. | [optional] 
**taxonomy** | [**SfvbLibraryTaxonomy**](SfvbLibraryTaxonomy.md) |  | [optional] 


