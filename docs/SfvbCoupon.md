# UltraCartRestApiV2.SfvbCoupon

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coupon** | [**Coupon**](Coupon.md) |  | [optional] 
**hash_sha256** | **String** | The hash of the coupon as stored now.  Send it back with an update or delete; a coupon changed since is refused with version_conflict. | [optional] 
**warnings** | **[String]** | What to know before changing this coupon, such as that auto order rebills apply it as it is at the time of the rebill. | [optional] 


