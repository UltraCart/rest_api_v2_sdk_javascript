# UltraCartRestApiV2.SfvbItemTranslationBatchRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_sha256** | **String** | The current_sha256 the dry run answered for this row.  Required to apply. | [optional] 
**field** | **String** | title, extended_description, or the word attribute, a colon and an attribute&#39;s name, for a text or HTML item attribute.  An attribute&#39;s translation shows only where the template renders it with getAttributeValueI18N or getAttributeI18N. | [optional] 
**language** | **String** | The language code.  To apply, send the code the dry run answered. | [optional] 
**merchant_item_id** | **String** | The item by its merchant item id, for a dry run.  Send this or merchant_item_oid, not both. | [optional] 
**merchant_item_oid** | **Number** | The item.  Required to apply; the dry run answers it for a row that named merchant_item_id. | [optional] 
**text** | **String** | The hand translation.  Must not be empty. | [optional] 


