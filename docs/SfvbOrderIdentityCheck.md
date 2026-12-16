# UltraCartRestApiV2.SfvbOrderIdentityCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **String** | Where in the payload, as a dotted path. | [optional] 
**form** | **String** | hashed (SHA-256) or plain. | [optional] 
**kind** | **String** | email or phone. | [optional] 
**leg** | **String** | pixel for the browser pixel payload, capi for the server to server payload. | [optional] 
**matches_order** | **Boolean** | True when the value is the order&#39;s own email or phone (hashed values are compared with the hash of the order&#39;s), false when it is not, null when the order has no value of that kind. | [optional] 


