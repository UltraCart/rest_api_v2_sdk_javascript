# UltraCartRestApiV2.SfvbApprovalCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **String** | The gated action to approve. | [optional] 
**affiliate_network** | [**SfvbAffiliateNetworkRequest**](SfvbAffiliateNetworkRequest.md) |  | [optional] 
**comms_list_import** | [**SfvbCommsProviderImportRequest**](SfvbCommsProviderImportRequest.md) |  | [optional] 
**comms_settings** | [**SfvbCommsSettingsUpdateRequest**](SfvbCommsSettingsUpdateRequest.md) |  | [optional] 
**content** | **String** | For a file.put_script write, the exact script to be written, at most 256 KB, and for a file.put_template write the exact template.  For tracking_html.put, the exact HTML the write will send, at most 256 KB.  UltraCart reviews it and keeps only its hash, so send the same bytes again on the write.  Leave it out for a revert, which names params.version. | [optional] 
**content_translation_rows** | [**[SfvbContentTranslationBatchRow]**](SfvbContentTranslationBatchRow.md) | For content.translation_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with blog_post_oid or path, field, language, text and current_sha256.  UltraCart keeps only their hash. | [optional] 
**coupon_item_batch** | [**SfvbCouponItemBatchRequest**](SfvbCouponItemBatchRequest.md) |  | [optional] 
**coupon_write** | [**SfvbCouponWrite**](SfvbCouponWrite.md) |  | [optional] 
**delegate_email** | **String** | Optional.  The email of a colleague on this account who should decide the request instead of the person who signed in.  They must hold an admin permission that covers the action; they get an email with a link and decide with their own authenticator code.  Any colleague who can&#39;t be used is refused with sfvb.delegate_not_allowed, for every reason alike.  The approval stays yours to poll and use. | [optional] 
**experiment_start** | [**SfvbExperimentStartRequest**](SfvbExperimentStartRequest.md) |  | [optional] 
**flow_backfill** | [**SfvbFlowBackfillRequest**](SfvbFlowBackfillRequest.md) |  | [optional] 
**item_attribute_rows** | [**[SfvbItemAttributeBatchRow]**](SfvbItemAttributeBatchRow.md) | For item.attribute_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with merchant_item_oid and current_sha256.  UltraCart keeps only their hash. | [optional] 
**item_default_page_rows** | [**[SfvbItemDefaultPageRow]**](SfvbItemDefaultPageRow.md) | For item.default_page, exactly the rows the apply will send - the dry run&#39;s ready rows, each with merchant_item_oid, page_oid and current_sha256.  UltraCart keeps only their hash. | [optional] 
**item_preorder** | [**SfvbItemPreorderRequest**](SfvbItemPreorderRequest.md) |  | [optional] 
**item_preorder_children** | [**SfvbItemPreorderChildrenRequest**](SfvbItemPreorderChildrenRequest.md) |  | [optional] 
**item_pricing** | [**SfvbItemPricingRequest**](SfvbItemPricingRequest.md) |  | [optional] 
**item_translation_rows** | [**[SfvbItemTranslationBatchRow]**](SfvbItemTranslationBatchRow.md) | For item.translation_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with merchant_item_oid, field, language, text and current_sha256.  UltraCart keeps only their hash. | [optional] 
**item_variations** | [**SfvbItemVariationsRequest**](SfvbItemVariationsRequest.md) |  | [optional] 
**params** | [**SfvbApprovalParams**](SfvbApprovalParams.md) |  | [optional] 
**postcard_test_mail** | [**SfvbCommsTestPostcardRequest**](SfvbCommsTestPostcardRequest.md) |  | [optional] 
**reason** | **String** | Why the agent wants to do this, in a sentence.  Shown to the person as unverified text, capped at 500 characters. | [optional] 
**redirect_rows** | [**[SfvbRedirectDeleteRow]**](SfvbRedirectDeleteRow.md) | For redirect.delete_batch, exactly the rows the batch delete will send, up to 5,000, each with its hash_sha256.  UltraCart keeps only their hash. | [optional] 
**segment_update** | [**SfvbCommsSegmentWriteRequest**](SfvbCommsSegmentWriteRequest.md) |  | [optional] 
**site_seo** | [**SfvbSiteSeoRequest**](SfvbSiteSeoRequest.md) |  | [optional] 
**smart_attribution** | [**SfvbSmartAttributionRequest**](SfvbSmartAttributionRequest.md) |  | [optional] 
**tracking_provider** | [**SfvbTrackingProviderRequest**](SfvbTrackingProviderRequest.md) |  | [optional] 
**transactional_email** | [**SfvbTransactionalEmailUpdateRequest**](SfvbTransactionalEmailUpdateRequest.md) |  | [optional] 



## Enum: ActionEnum


* `file.delete` (value: `"file.delete"`)

* `blog_post.delete` (value: `"blog_post.delete"`)

* `file.put_script` (value: `"file.put_script"`)

* `file.put_template` (value: `"file.put_template"`)

* `redirect.delete_batch` (value: `"redirect.delete_batch"`)

* `experiment.start` (value: `"experiment.start"`)

* `experiment.end` (value: `"experiment.end"`)

* `upsell.enable` (value: `"upsell.enable"`)

* `item.attribute_batch` (value: `"item.attribute_batch"`)

* `item.pricing` (value: `"item.pricing"`)

* `item.preorder` (value: `"item.preorder"`)

* `item.variations` (value: `"item.variations"`)

* `item.default_page` (value: `"item.default_page"`)

* `item.translation_batch` (value: `"item.translation_batch"`)

* `twilio_account.delete` (value: `"twilio_account.delete"`)

* `sending_domain.delete` (value: `"sending_domain.delete"`)

* `sequence_step.delete` (value: `"sequence_step.delete"`)

* `sequence_step.move` (value: `"sequence_step.move"`)

* `sequence_step.enable_postcard` (value: `"sequence_step.enable_postcard"`)

* `segment.update` (value: `"segment.update"`)

* `smart_attribution.change` (value: `"smart_attribution.change"`)

* `smart_attribution.delete` (value: `"smart_attribution.delete"`)

* `tracking_provider.change` (value: `"tracking_provider.change"`)

* `tracking_provider.clear` (value: `"tracking_provider.clear"`)

* `tracking_html.put` (value: `"tracking_html.put"`)

* `affiliate_network.change` (value: `"affiliate_network.change"`)

* `affiliate_network.delete` (value: `"affiliate_network.delete"`)

* `site_seo.change` (value: `"site_seo.change"`)

* `transactional_email.update` (value: `"transactional_email.update"`)

* `comms_settings.update` (value: `"comms_settings.update"`)

* `comms_list.import` (value: `"comms_list.import"`)

* `postcard.test_mail` (value: `"postcard.test_mail"`)

* `flow.backfill` (value: `"flow.backfill"`)

* `page.move` (value: `"page.move"`)

* `storefront_cache.flush` (value: `"storefront_cache.flush"`)

* `cli.location` (value: `"cli.location"`)

* `content.translation_batch` (value: `"content.translation_batch"`)

* `order.pii_read` (value: `"order.pii_read"`)

* `coupon.create` (value: `"coupon.create"`)

* `coupon.update` (value: `"coupon.update"`)

* `coupon.delete` (value: `"coupon.delete"`)

* `coupon.item_batch` (value: `"coupon.item_batch"`)




