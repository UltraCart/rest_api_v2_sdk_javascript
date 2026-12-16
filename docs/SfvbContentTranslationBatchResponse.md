# UltraCartRestApiV2.SfvbContentTranslationBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**applied** | **Boolean** | True after an apply. | [optional] 
**change** | **Number** | Rows that would be stored, from a dry run. | [optional] 
**deferred** | **Number** | Rows the apply ran out of time for.  Nothing about them changed; send them again as a new batch. | [optional] 
**error** | **Number** | Rows that could not be stored, after an apply. | [optional] 
**fields** | **[String]** | The fields of the rows that would be stored, or were. | [optional] 
**invalid** | **Number** | Rows refused by the checks. | [optional] 
**languages** | **[String]** | The languages of the rows that would be stored, or were. | [optional] 
**not_found** | **Number** | Rows naming a blog post or page that does not exist on this storefront. | [optional] 
**plan_hash** | **String** | The hash of the rows answered as change, with their current_sha256.  Apply exactly those rows with this hash. | [optional] 
**rows** | [**[SfvbContentTranslationBatchRowResult]**](SfvbContentTranslationBatchRowResult.md) | One result per row, in request order. | [optional] 
**skipped_hand** | **Number** | Rows left alone because a hand translation is already there. | [optional] 
**stale** | **Number** | Rows skipped because the translation changed since the dry run. | [optional] 
**subject_count** | **Number** | Distinct blog posts or pages with at least one row that would be stored, or was. | [optional] 
**total** | **Number** | Rows checked. | [optional] 
**updated** | **Number** | Rows stored, after an apply. | [optional] 


