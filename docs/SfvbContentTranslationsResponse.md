# UltraCartRestApiV2.SfvbContentTranslationsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **Number** | The blog post, when reading a blog post. | [optional] 
**catalog_group_oid** | **Number** | The page&#39;s catalog group oid, when reading a page. | [optional] 
**fields** | [**[SfvbContentTranslationField]**](SfvbContentTranslationField.md) | A blog post&#39;s title, body and excerpt, or a page&#39;s title, description and each text or HTML attribute with a value. | [optional] 
**hash_sha256** | **String** | Over the English and every enabled language of every field, even when one language was asked for.  Send it as If-Match to change a translation. | [optional] 
**languages** | **[String]** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. | [optional] 
**path** | **String** | The page path, when reading a page. | [optional] 


