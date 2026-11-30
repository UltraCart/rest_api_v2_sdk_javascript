# UltraCartRestApiV2.SfvbItemTranslationBatchRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_sha256** | **String** | The current_sha256 the dry run answered for this row.  Required to apply. | [optional] 
**field** | **String** | title or extended_description. | [optional] 
**language** | **String** | The language code.  To apply, send the code the dry run answered. | [optional] 
**merchant_item_id** | **String** | The item by its merchant item id, for a dry run.  Send this or merchant_item_oid, not both. | [optional] 
**merchant_item_oid** | **Number** | The item.  Required to apply; the dry run answers it for a row that named merchant_item_id. | [optional] 
**text** | **String** | The hand translation.  Must not be empty. | [optional] 



## Enum: FieldEnum


* `title` (value: `"title"`)

* `extended_description` (value: `"extended_description"`)




