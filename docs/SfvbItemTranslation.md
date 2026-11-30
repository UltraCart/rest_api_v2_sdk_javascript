# UltraCartRestApiV2.SfvbItemTranslation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**editor_source** | **String** | What the item editor&#39;s translation dialog shows, which a save there copies to shoppers. | [optional] 
**editor_text** | **String** | The text the item editor&#39;s translation dialog shows. | [optional] 
**hand_protected** | **Boolean** | True when either store holds a hand translation.  A batch skips this field and language. | [optional] 
**language** | **String** | The three-letter language code, such as CHI or JPN. | [optional] 
**source** | **String** | Where shoppers&#39; text comes from now. | [optional] 
**text** | **String** | The text shoppers see in this language.  Absent when pending or none. | [optional] 



## Enum: EditorSourceEnum


* `hand` (value: `"hand"`)

* `machine` (value: `"machine"`)

* `none` (value: `"none"`)





## Enum: SourceEnum


* `hand` (value: `"hand"`)

* `machine` (value: `"machine"`)

* `pending` (value: `"pending"`)

* `none` (value: `"none"`)




