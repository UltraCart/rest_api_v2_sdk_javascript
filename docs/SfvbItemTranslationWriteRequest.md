# UltraCartRestApiV2.SfvbItemTranslationWriteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **String** | title, extended_description, or the word attribute, a colon and an attribute&#39;s name, for a text or HTML item attribute.  An attribute&#39;s translation shows only where the template renders it with getAttributeValueI18N or getAttributeI18N. | [optional] 
**language** | **String** | The language code, such as CHI, or its two-letter code.  Must be enabled on the storefront. | [optional] 
**merchant_item_id** | **String** | The item by its merchant item id. | [optional] 
**merchant_item_oid** | **Number** | The item.  Send this or merchant_item_id, not both. | [optional] 
**text** | **String** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional] 


