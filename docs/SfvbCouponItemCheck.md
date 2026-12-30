# UltraCartRestApiV2.SfvbCouponItemCheck

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exact** | **Boolean** | True when the stored id is exactly the one sent, case included.  A batch with any inexact item cannot be applied. | [optional] 
**exists** | **Boolean** | True when an item with this id exists, in any case. | [optional] 
**item** | **String** | The item id as sent. | [optional] 
**stored_item_id** | **String** | The item id as the item stores it.  Absent when it does not exist. | [optional] 


