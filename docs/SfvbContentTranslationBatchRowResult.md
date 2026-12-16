# UltraCartRestApiV2.SfvbContentTranslationBatchRowResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**blog_post_oid** | **Number** | The blog post, on the batch for blog posts. | [optional] 
**current_sha256** | **String** | The state of this field and language now.  Send it back to apply. | [optional] 
**current_source** | **String** | What shoppers see now in this language. | [optional] 
**field** | **String** | The field, normalized. | [optional] 
**language** | **String** | The language code. | [optional] 
**message** | **String** | Why a row is invalid, skipped, stale, error or deferred. | [optional] 
**path** | **String** | The page path, normalized, on the batch for pages. | [optional] 
**result** | **String** | change from a dry run, updated after an apply, skipped_hand (a hand translation is there and is never overwritten), stale (changed since the dry run), not_found, invalid, error when it could not be stored, or deferred when the apply ran out of time before reaching it (nothing changed, send it again). | [optional] 
**row** | **Number** | The row&#39;s position in the request, from 1. | [optional] 



## Enum: CurrentSourceEnum


* `hand` (value: `"hand"`)

* `machine` (value: `"machine"`)

* `pending` (value: `"pending"`)

* `none` (value: `"none"`)





## Enum: ResultEnum


* `change` (value: `"change"`)

* `skipped_hand` (value: `"skipped_hand"`)

* `updated` (value: `"updated"`)

* `stale` (value: `"stale"`)

* `not_found` (value: `"not_found"`)

* `invalid` (value: `"invalid"`)

* `error` (value: `"error"`)

* `deferred` (value: `"deferred"`)




