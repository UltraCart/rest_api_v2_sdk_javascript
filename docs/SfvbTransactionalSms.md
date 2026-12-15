# UltraCartRestApiV2.SfvbTransactionalSms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **String** | The message, with handlebar tokens such as {{orderId}}.  The stock message when none is saved yet. | [optional] 
**content_is_stock** | **Boolean** | True when content is the stock message because none is saved.  Turning the text on saves it. | [optional] 
**enabled** | **Boolean** | True when the text is sent.  It goes to the order&#39;s phone number (cell, then shipping, then billing). | [optional] 
**max_length** | **Number** | The longest message allowed, in characters. | [optional] 
**phone_number** | **String** | The Twilio phone number (E.164) it is sent from, or none yet. | [optional] 
**tokens** | **[String]** | The handlebar tokens this notification&#39;s message can use. | [optional] 


