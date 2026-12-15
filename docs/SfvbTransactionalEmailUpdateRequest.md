# UltraCartRestApiV2.SfvbTransactionalEmailUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_options** | [**[SfvbTransactionalDeliveryOption]**](SfvbTransactionalDeliveryOption.md) | Options to turn on or off, each by name with selected. | [optional] 
**dry_run** | **Boolean** | True to check the change and show it without writing anything or using an approval. | [optional] 
**sending_domain_uuid** | **String** | A sending domain on this account. | [optional] 
**sending_name** | **String** | The from name. | [optional] 
**sending_user** | **String** | The part of the from address before the at sign. | [optional] 
**sms_content** | **String** | The text message, using only this notification&#39;s tokens. | [optional] 
**sms_enabled** | **Boolean** | True to send the text message, false to stop.  Turning it on with no number uses the storefront&#39;s SMS number, and with no message saves the stock one. | [optional] 
**sms_phone_number** | **String** | A phone number (E.164) on the account&#39;s Twilio account to send the text from. | [optional] 
**subject** | **String** | The subject line, 1 to 150 characters. | [optional] 


