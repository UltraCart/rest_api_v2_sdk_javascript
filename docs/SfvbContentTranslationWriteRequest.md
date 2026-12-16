# UltraCartRestApiV2.SfvbContentTranslationWriteRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **Number** | The blog post, on the batch for blog posts. | [optional] 
**field** | **String** | For a blog post title, body or excerpt.  For a page title, description, or the word attribute, a colon and a page attribute&#39;s name, for a text or HTML page attribute.  A page attribute&#39;s translation shows only where the template renders it with getAttributeI18N. | [optional] 
**language** | **String** | The language code, such as FRE, or its two-letter code.  Must be enabled on the storefront. | [optional] 
**path** | **String** | The page path, such as /shop/, when writing a page. | [optional] 
**text** | **String** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. | [optional] 


