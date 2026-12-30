# UltraCartRestApiV2.SfvbApprovalParams

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**affiliate_network_oid** | **Number** | The affiliate network, for affiliate_network.change and affiliate_network.delete.  0 or left out for affiliate_network.change of a network the create call will add. | [optional] 
**after_step_uuid** | **String** | For sequence_step.move, the step it moves after.  Or branch_step_uuid with side. | [optional] 
**attribute_names** | **[String]** | For item.attribute_batch, the attributes the batch would change.  Set by the server. | [optional] 
**blog_post_oid** | **Number** | The blog post, for blog_post.delete. | [optional] 
**branch_step_uuid** | **String** | For sequence_step.move, the condition, split or inboxgeek step it moves to the start of a side of. | [optional] 
**content_sha256** | **String** | For file.put_script, file.put_template and tracking_html.put, the SHA-256 of the exact bytes approved, and for affiliate_network.change the SHA-256 of the conversion pixel.  Set by the server, never by the caller.  The write must send bytes with this hash. | [optional] 
**coupon_count** | **Number** | For coupon.item_batch, how many coupons the batch would change when it was requested.  Set by the server. | [optional] 
**coupon_oid** | **Number** | For coupon.update and coupon.delete, the coupon. | [optional] 
**domain** | **String** | For sending_domain.delete, the sending domain. | [optional] 
**esp_twilio_uuid** | **String** | For twilio_account.delete, the Twilio account&#39;s esp_twilio_uuid, as GET comms/twilio_account returns it. | [optional] 
**experiment_oid** | **Number** | For experiment.end, the experiment to end. | [optional] 
**ip** | **String** | For cli.location, the IPv4 address the StoreFront CLI sign-in asks to be used from.  Set by the server from the caller&#39;s own address, never by the caller. | [optional] 
**item_count** | **Number** | For item.attribute_batch, how many items the batch would change when it was requested.  Set by the server. | [optional] 
**merchant_code_prefix** | **String** | For coupon.item_batch, the code prefix of the coupons it changes.  Set by the server. | [optional] 
**merchant_item_oid** | **Number** | For item.pricing, the item whose pricing changes. | [optional] 
**new_path** | **String** | For page.move, where the page goes, exactly as the move will send it.  path is the page as it is now. | [optional] 
**order_ids** | **[String]** | For order.pii_read, the orders whose customer details the AI agent may read, up to 25, all placed on the approval&#39;s storefront.  The approval covers any number of reads of them for one hour. | [optional] 
**pages_moved** | **Number** | For page.move, how many pages move, the page itself included, when it was requested.  Set by the server. | [optional] 
**path** | **String** | The file path, for file.delete, file.put_script and file.put_template, or the page path for experiment.start of a page experiment.  Exactly as the gated call will send it. | [optional] 
**redirect_old_url** | **String** | For page.move, 301 when the move also redirects the old addresses, as the move will send it.  Left out or none for no redirect. | [optional] 
**request_sha256** | **String** | For experiment.start of a url experiment, the hash of the checked experiment approved, for item.pricing, tracking_provider.change and affiliate_network.change the hash of the change, and for smart_attribution.change the hash of the configuration the change would store, and for coupon.create and coupon.update the hash of the coupon sent.  Set by the server.  The gated call must send the same. | [optional] 
**rows_sha256** | **String** | For redirect.delete_batch, item.attribute_batch and coupon.item_batch, the plan_hash of the exact rows approved.  Set by the server.  The batch must send rows with this hash. | [optional] 
**rule_count** | **Number** | For redirect.delete_batch, how many rules the batch would delete when it was requested.  Set by the server. | [optional] 
**segment_uuid** | **String** | The segment whose rule changes, for segment.update. | [optional] 
**sequence_uuid** | **String** | The communication sequence, for sequence_step.delete, sequence_step.move and sequence_step.enable_postcard. | [optional] 
**side** | **String** | For sequence_step.move with branch_step_uuid, the side&#39;s label from the sequence read. | [optional] 
**slot** | **String** | For experiment.start of a page experiment, the page body name, which defaults to body.  For tracking_html.put, tracking or conversion. | [optional] 
**step_uuid** | **String** | The step to remove, for sequence_step.delete, to move, for sequence_step.move, or to turn on, for sequence_step.enable_postcard. | [optional] 
**tracking_provider** | **String** | The tracking provider key, for tracking_provider.change and tracking_provider.clear. | [optional] 
**upsell_kind** | **String** | For upsell.enable, what to switch on. | [optional] 
**upsell_oid** | **Number** | For upsell.enable, the oid of the offer or path to switch on. | [optional] 
**version** | **Number** | For file.put_script and file.put_template, the history version a revert restores.  Leave it out, and send content instead, for a write. | [optional] 
**widget_id** | **String** | For experiment.start of a page experiment, the id of the experiment element. | [optional] 
**winner_variation_number** | **Number** | For experiment.end, the winning variation.  Leave it out to end without a winner, and leave it out of the end call too. | [optional] 



## Enum: UpsellKindEnum


* `offer` (value: `"offer"`)

* `path` (value: `"path"`)




