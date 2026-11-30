# UltraCartRestApiV2.SfvbItemTranslationsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fields** | [**[SfvbItemTranslationField]**](SfvbItemTranslationField.md) | title, then extended_description. | [optional] 
**hash_sha256** | **String** | Over the English and every enabled language of both fields, even when one language was asked for.  Send it as If-Match to change a translation. | [optional] 
**languages** | **[String]** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. | [optional] 
**merchant_item_id** | **String** | The item&#39;s merchant item id. | [optional] 
**merchant_item_oid** | **Number** | The item. | [optional] 


