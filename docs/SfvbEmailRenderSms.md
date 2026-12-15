# UltraCartRestApiV2.SfvbEmailRenderSms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**draft** | **Boolean** | True when sms_content was rendered instead of the saved message. | [optional] 
**empty_tokens** | **[String]** | Tokens the message uses that came out empty for this order. | [optional] 
**encoding** | **String** | GSM-7, or UCS-2 when a character isn&#39;t in the GSM alphabet (fewer characters fit in each message). | [optional] 
**length** | **Number** | Its length in characters. | [optional] 
**notes** | **[String]** | What to know about this preview. | [optional] 
**segments** | **Number** | How many messages it is sent as; carriers bill each. | [optional] 
**text** | **String** | The message with its tokens filled in.  Links are shown in full; a send shortens them. | [optional] 


