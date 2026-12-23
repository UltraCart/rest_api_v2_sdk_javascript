# UltraCartRestApiV2.SfvbSmartAttributionRecognizedSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **String** | paid, owned or external affiliate. | [optional] 
**click_id** | **String** | A click identifier parameter, such as gclid.  Null when this entry is a utm_source value. | [optional] 
**needs_paid_medium** | **Boolean** | True when the source counts only with a utm_medium from paid_mediums. | [optional] 
**platform** | **String** | The platform it credits, as Smart Attribution names it.  A storefront credits it only once that platform is in its platforms. | [optional] 
**source** | **String** | A utm_source value, lowercase.  Null when this entry is a click identifier. | [optional] 


