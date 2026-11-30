# UltraCartRestApiV2.SfvbItemTranslationWriteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **String** | title or extended_description. | [optional] 
**language** | **String** | The language code, such as CHI, or its two-letter code.  Must be enabled on the storefront. | [optional] 
**merchant_item_id** | **String** | The item by its merchant item id. | [optional] 
**merchant_item_oid** | **Number** | The item.  Send this or merchant_item_id, not both. | [optional] 
**text** | **String** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional] 



## Enum: FieldEnum


* `title` (value: `"title"`)

* `extended_description` (value: `"extended_description"`)




