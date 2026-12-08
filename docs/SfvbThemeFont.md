# UltraCartRestApiV2.SfvbThemeFont

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**families** | [**[SfvbThemeFontFamily]**](SfvbThemeFontFamily.md) | Ordered font stack.  The browser uses the first one it can load, so a generic family belongs last as the fallback. | [optional] 
**size** | **String** | Font size as a number without units, for example 16.  Empty means the theme decides. | [optional] 
**style** | **String** | CSS font style, normal or italic.  Empty means the theme decides.  Applied wherever the slot&#39;s family and weight apply. | [optional] 
**weight** | **String** | CSS font weight, for example 400 or bold.  Empty means the theme decides. | [optional] 



## Enum: StyleEnum


* `empty` (value: `""`)

* `normal` (value: `"normal"`)

* `italic` (value: `"italic"`)




