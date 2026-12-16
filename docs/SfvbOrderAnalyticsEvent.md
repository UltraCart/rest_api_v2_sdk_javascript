# UltraCartRestApiV2.SfvbOrderAnalyticsEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**capi_payload** | **String** | The server to server payload as JSON.  Identity data is masked unless customer details are approved, when it is exactly as sent. | [optional] 
**capi_response** | **String** | The provider&#39;s response to the server to server send.  Null when skipped. | [optional] 
**capi_status** | **String** | The server to server leg&#39;s status, SENT, DEDUPED, ERROR or SKIPPED, or null when there was none.  DEDUPED is healthy, the provider merged it with the pixel. | [optional] 
**content_ids** | **String** | The content or product ids, as a JSON array. | [optional] 
**currency** | **String** | The currency of value. | [optional] 
**event_dts** | **String** | When the first leg was recorded, as an ISO 8601 date and time. | [optional] 
**event_id** | **String** | The correlation id shared by the two legs.  A purchase uses the order id. | [optional] 
**event_name** | **String** | The provider&#39;s event name, such as Purchase or AddToCart. | [optional] 
**identity_checks** | [**[SfvbOrderIdentityCheck]**](SfvbOrderIdentityCheck.md) | Each email or phone value either leg sent, and whether it matches the order. | [optional] 
**num_items** | **String** | The number of items, when the payload has it. | [optional] 
**pixel_fired** | **Boolean** | True when the browser pixel leg was recorded. | [optional] 
**pixel_payload** | **String** | The browser pixel payload as JSON.  Identity data is masked, and UltraCart&#39;s own underscore keys are dropped, unless customer details are approved, when it is exactly as recorded. | [optional] 
**platform** | **String** | The provider, such as Facebook, GA4, TikTok, Pinterest, BingAds, Klaviyo, Northbeam, TagManager, Iterable, Converge or Snapchat. | [optional] 
**skip_reason** | **String** | Why the server to server send was deliberately not made, when capi_status is SKIPPED. | [optional] 
**url** | **String** | The page the event was sent from, without its query string. | [optional] 
**value** | **String** | The event value, read the same way for every provider. | [optional] 


