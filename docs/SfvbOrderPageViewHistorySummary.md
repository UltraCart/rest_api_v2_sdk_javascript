# UltraCartRestApiV2.SfvbOrderPageViewHistorySummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**capi_count** | **Number** | Events with a server to server leg, including errors and skips. | [optional] 
**entry_source** | **String** | The first utm_source seen, or Direct. | [optional] 
**error_count** | **Number** | Events whose server to server send failed. | [optional] 
**event_count** | **Number** | Analytics provider events. | [optional] 
**identity_mismatch_count** | **Number** | Identity values sent that do not match the order. | [optional] 
**pages_viewed** | **Number** | Pages viewed, not counting upsell closer rows. | [optional] 
**platforms** | **[String]** | The providers with at least one event. | [optional] 
**referrer_host** | **String** | The host the session came from, or null for a direct visit. | [optional] 
**session_span_seconds** | **Number** | Seconds from the first row to the last. | [optional] 
**skip_count** | **Number** | Events whose server to server send was deliberately skipped. | [optional] 


