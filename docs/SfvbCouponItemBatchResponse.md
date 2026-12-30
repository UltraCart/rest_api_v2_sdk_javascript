# UltraCartRestApiV2.SfvbCouponItemBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**appliable** | **Boolean** | False when an item the operations add is missing or not spelled exactly, or no coupon would change. | [optional] 
**applied** | **Boolean** | True after an apply. | [optional] 
**change** | **Number** | Coupons that would change, from a dry run. | [optional] 
**coupons** | [**[SfvbCouponItemBatchCouponResult]**](SfvbCouponItemBatchCouponResult.md) | One result per coupon, ordered by merchant code. | [optional] 
**different_structure** | **Number** | Coupons of another type, or lacking a group the operations name.  Never changed. | [optional] 
**error** | **Number** | Coupons that could not be saved, after an apply. | [optional] 
**expired** | **Number** | Of total, coupons whose expiration date has passed. | [optional] 
**invalid** | **Number** | Coupons the operations would leave invalid, such as an empty group. | [optional] 
**items_check** | [**[SfvbCouponItemCheck]**](SfvbCouponItemCheck.md) | Each item the operations add, checked against the items on this account. | [optional] 
**missing_items** | **Number** | Coupons where an item to replace or remove is not in its group.  Never changed. | [optional] 
**not_started** | **Number** | Of total, coupons whose start date is ahead. | [optional] 
**plan_hash** | **String** | The hash of the change coupons with their current_sha256 and the operations.  Apply exactly those coupons with this hash. | [optional] 
**stale** | **Number** | Coupons changed since the dry run, so not written. | [optional] 
**total** | **Number** | Coupons whose code starts with the prefix, whatever their dates, or the coupons an apply sent. | [optional] 
**unchanged** | **Number** | Coupons already as the operations leave them. | [optional] 
**updated** | **Number** | Coupons written, after an apply. | [optional] 
**warnings** | **[String]** | What a write would also change, such as auto order rebills. | [optional] 


