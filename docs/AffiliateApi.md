# UltraCartRestApiV2.AffiliateApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteAffiliate**](AffiliateApi.md#deleteAffiliate) | **DELETE** /affiliate/affiliates/{affiliate_oid} | Delete an affiliate
[**getAffiliate**](AffiliateApi.md#getAffiliate) | **GET** /affiliate/affiliates/{affiliate_oid} | Retrieve an affiliate
[**getAffiliatesByQuery**](AffiliateApi.md#getAffiliatesByQuery) | **POST** /affiliate/affiliates/query | Retrieve affiliates
[**getClicksByQuery**](AffiliateApi.md#getClicksByQuery) | **POST** /affiliate/clicks/query | Retrieve clicks
[**getLedgersByQuery**](AffiliateApi.md#getLedgersByQuery) | **POST** /affiliate/ledgers/query | Retrieve ledger entries
[**insertAffiliate**](AffiliateApi.md#insertAffiliate) | **POST** /affiliate/affiliates | Insert an affiliate
[**sendAffiliateWelcomeEmail**](AffiliateApi.md#sendAffiliateWelcomeEmail) | **POST** /affiliate/affiliates/{affiliate_oid}/welcome_email | Send a welcome email to an affiliate
[**updateAffiliate**](AffiliateApi.md#updateAffiliate) | **PUT** /affiliate/affiliates/{affiliate_oid} | Update an affiliate



## deleteAffiliate

> deleteAffiliate(affiliate_oid)

Delete an affiliate

Delete an affiliate on the UltraCart account.  The affiliate is disabled within the active affiliate program; their ledger and click history is preserved. 


### Example

```javascript
import {affiliateApi} from '../api.js';

/**
 * deleteAffiliate disables an affiliate within the active affiliate program (a soft delete). The
 * affiliate's click and ledger history is preserved; they simply stop appearing in the default
 * active-only listings.
 *
 * To stay self-contained this sample first inserts a throwaway affiliate, then deletes it using the
 * oid returned from the insert. In your own code you would already have the oid.
 * This call changes data. Requires the affiliate_write permission.
 */
export class DeleteAffiliate {
    static async execute() {
        console.log("--- deleteAffiliate ---");

        try {
            // Insert an affiliate so we have something to delete.
            const affiliate = {
                first_name: "Delete",
                last_name: "Sample",
                email: "delete.sample@example.com",
                status: "Active"
            };
            const insertResponse = await new Promise((resolve, reject) => {
                affiliateApi.insertAffiliate(affiliate, {}, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });
            const affiliateOid = insertResponse.affiliate.affiliate_oid;
            console.log(`Inserted temporary affiliate, oid = ${affiliateOid}`);

            // Now disable (soft delete) it.
            await new Promise((resolve, reject) => {
                affiliateApi.deleteAffiliate(affiliateOid, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });
            console.log(`Deleted (disabled) affiliate oid = ${affiliateOid}`);
        } catch (error) {
            console.error("Error:", error);
        }
    }
}

// Optional: If you want to call the method
// DeleteAffiliate.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **Number**| The affiliate oid to delete. | 

### Return type

null (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getAffiliate

> AffiliateResponse getAffiliate(affiliate_oid, opts)

Retrieve an affiliate

Retrieves a single affiliate using the specified affiliate oid. 


### Example

```javascript
import {affiliateApi} from '../api.js';

/**
 * getAffiliate retrieves a single affiliate by its oid. Use the optional _expand value in the opts
 * object to control which child objects are returned.
 *
 * To stay self-contained this sample first queries for an affiliate, then re-reads it by oid. In
 * your own code you would already have the oid.
 * Requires the affiliate_read permission.
 */
export class GetAffiliate {
    static async execute() {
        console.log("--- getAffiliate ---");

        try {
            // Find an affiliate to read.
            const queryResponse = await new Promise((resolve, reject) => {
                affiliateApi.getAffiliatesByQuery({status: "Active"}, {_limit: 1, _offset: 0, _sort: "affiliate_oid"}, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });

            const affiliates = queryResponse.affiliates || [];
            if (affiliates.length === 0) {
                console.log("No affiliates found to retrieve. Run insertAffiliate.js first.");
                return;
            }

            const affiliateOid = affiliates[0].affiliate_oid;

            const apiResponse = await new Promise((resolve, reject) => {
                affiliateApi.getAffiliate(affiliateOid, {}, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });
            const affiliate = apiResponse.affiliate;

            console.log(`Affiliate oid ${affiliate.affiliate_oid}`);
            console.log(`  Name:   ${affiliate.first_name} ${affiliate.last_name}`);
            console.log(`  Email:  ${affiliate.email}`);
            console.log(`  Status: ${affiliate.status}`);
        } catch (error) {
            console.error("Error:", error);
        }
    }
}

// Optional: If you want to call the method
// GetAffiliate.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **Number**| The affiliate oid to retrieve. | 
 **_expand** | **String**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getAffiliatesByQuery

> AffiliatesResponse getAffiliatesByQuery(affiliate_query, opts)

Retrieve affiliates

Retrieves a group of affiliates from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the affiliates returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Example

```javascript
import {affiliateApi} from '../api.js';

/**
 * getAffiliatesByQuery returns the affiliates that match the supplied criteria. Every field on the
 * affiliate query is optional, but you must supply at least one; an empty query returns a 400 bad
 * request. Pagination and sort are passed in the opts object as _limit, _offset, and _sort.
 *
 * This sample searches for active affiliates and prints the first page of results.
 * Requires the affiliate_read permission.
 */
export class GetAffiliatesByQuery {
    static async execute() {
        console.log("--- getAffiliatesByQuery ---");

        const affiliateQuery = {status: "Active"};
        const opts = {
            _limit: 100,
            _offset: 0,
            _sort: "affiliate_oid"
        };

        try {
            const apiResponse = await new Promise((resolve, reject) => {
                affiliateApi.getAffiliatesByQuery(affiliateQuery, opts, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });

            const affiliates = apiResponse.affiliates || [];
            console.log(`Found ${affiliates.length} active affiliate(s)`);
            affiliates.forEach((affiliate) => {
                console.log(`  oid ${affiliate.affiliate_oid} - ${affiliate.first_name} ${affiliate.last_name} <${affiliate.email}>`);
            });
        } catch (error) {
            console.error("Error:", error);
        }
    }
}

// Optional: If you want to call the method
// GetAffiliatesByQuery.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_query** | [**AffiliateQuery**](AffiliateQuery.md)| Affiliate query | 
 **_limit** | **Number**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100]
 **_offset** | **Number**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **_sort** | **String**| The sort order of the affiliates.  See Sorting documentation for examples of using multiple values and sorting by ascending and descending. | [optional] 

### Return type

[**AffiliatesResponse**](AffiliatesResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## getClicksByQuery

> AffiliateClicksResponse getClicksByQuery(click_query, opts)

Retrieve clicks

Retrieves a group of clicks from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the clicks returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Example

```javascript
// Internal API. No sample provided.
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **click_query** | [**AffiliateClickQuery**](AffiliateClickQuery.md)| Click query | 
 **_limit** | **Number**| The maximum number of records to return on this one API call. (Maximum 10000) | [optional] [default to 10000]
 **_offset** | **Number**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **_expand** | **String**| The object expansion to perform on the result.  Only option is link. | [optional] 

### Return type

[**AffiliateClicksResponse**](AffiliateClicksResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## getLedgersByQuery

> AffiliateLedgersResponse getLedgersByQuery(ledger_query, opts)

Retrieve ledger entries

Retrieves a group of ledger entries from the account based on a query object.  If no parameters are specified, the API call will fail with a bad request error.  Always specify some parameters to limit the scope of the ledgers returned to ones you are truly interested in.  You will need to make multiple API calls in order to retrieve the entire result set since this API performs result set pagination. 


### Example

```javascript
// Internal API. No sample provided.
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ledger_query** | [**AffiliateLedgerQuery**](AffiliateLedgerQuery.md)| Ledger query | 
 **_limit** | **Number**| The maximum number of records to return on this one API call. (Maximum 200) | [optional] [default to 100]
 **_offset** | **Number**| Pagination of the record set.  Offset is a zero based index. | [optional] [default to 0]
 **_expand** | **String**| The object expansion to perform on the result.  Only option is link. | [optional] 

### Return type

[**AffiliateLedgersResponse**](AffiliateLedgersResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## insertAffiliate

> AffiliateResponse insertAffiliate(affiliate, opts)

Insert an affiliate

Insert an affiliate on the UltraCart account.  The affiliate is created within the merchant&#39;s active affiliate program. 


### Example

```javascript
import {affiliateApi} from '../api.js';

/**
 * insertAffiliate creates a single affiliate within the merchant's active affiliate program. Only
 * a handful of fields are required to get started; the rest default sensibly (status defaults to
 * Active).
 *
 * This sample inserts a new affiliate and prints the oid assigned by the server.
 * This call changes data. Requires the affiliate_write permission.
 */
export class InsertAffiliate {
    static async execute() {
        console.log("--- insertAffiliate ---");

        const affiliate = {
            first_name: "Sample",
            last_name: "Affiliate",
            company_name: "Sample Affiliate LLC",
            email: "sample.affiliate@example.com",
            city: "Atlanta",
            state: "GA",
            postal_code: "30303",
            country_code: "US",
            status: "Active"
        };

        try {
            const apiResponse = await new Promise((resolve, reject) => {
                affiliateApi.insertAffiliate(affiliate, {}, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });
            const created = apiResponse.affiliate;
            console.log(`Inserted affiliate, oid = ${created.affiliate_oid}`);
            console.log(`  ${created.first_name} ${created.last_name} <${created.email}>`);
        } catch (error) {
            console.error("Error:", error);
        }
    }
}

// Optional: If you want to call the method
// InsertAffiliate.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate** | [**Affiliate**](Affiliate.md)| Affiliate to insert | 
 **send_welcome_email** | **Boolean**| Whether to send a welcome email to the affiliate after it is created.  Defaults to false. | [optional] [default to false]
 **_expand** | **String**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json


## sendAffiliateWelcomeEmail

> sendAffiliateWelcomeEmail(affiliate_oid)

Send a welcome email to an affiliate

Sends a welcome email to the specified affiliate using the welcome letter configured on the merchant&#39;s active affiliate program. 


### Example

```javascript
import {affiliateApi} from '../api.js';

/**
 * sendAffiliateWelcomeEmail sends a welcome email to the specified affiliate using the welcome letter
 * configured on the merchant's active affiliate program. The only parameter is the affiliate oid.
 * Nothing is returned on success.
 *
 * Caveats:
 * - This sends a real email to the affiliate's email address every time it is called.
 * - Requires the affiliate_write permission.
 * - If you are creating a new affiliate, insertAffiliate accepts an optional send_welcome_email flag
 *   that does the same thing as part of the insert.
 *
 * Replace the affiliate oid below with one of your own. To find one, call getAffiliatesByQuery.
 */
export class SendAffiliateWelcomeEmail {
    static async execute() {
        console.log("--- sendAffiliateWelcomeEmail ---");

        const affiliateOid = 94822;

        try {
            await new Promise((resolve, reject) => {
                affiliateApi.sendAffiliateWelcomeEmail(affiliateOid, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });
            console.log(`Welcome email sent to affiliate oid = ${affiliateOid}`);
        } catch (error) {
            console.error("Error:", error);
        }
    }
}

// Optional: If you want to call the method
// SendAffiliateWelcomeEmail.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **Number**| The affiliate oid to send the welcome email to. | 

### Return type

null (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## updateAffiliate

> AffiliateResponse updateAffiliate(affiliate_oid, affiliate, opts)

Update an affiliate

Update an affiliate on the UltraCart account.  This is a full replacement of the affiliate; omitted fields are reset to their defaults, with the exception of password which is only changed when supplied. 


### Example

```javascript
import {affiliateApi} from '../api.js';

/**
 * updateAffiliate replaces an existing affiliate. This is a full replacement (PUT): any field you
 * omit is reset to its default, with the single exception of password, which is left unchanged when
 * not supplied. The safe pattern is therefore get -> modify -> update.
 *
 * To stay self-contained this sample first inserts an affiliate, then updates its company name.
 * This call changes data. Requires the affiliate_write permission.
 */
export class UpdateAffiliate {
    static async execute() {
        console.log("--- updateAffiliate ---");

        try {
            // Insert one so we have something to update.
            const newAffiliate = {
                first_name: "Update",
                last_name: "Sample",
                email: "update.sample@example.com",
                status: "Active"
            };
            const insertResponse = await new Promise((resolve, reject) => {
                affiliateApi.insertAffiliate(newAffiliate, {}, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });
            const affiliateOid = insertResponse.affiliate.affiliate_oid;
            console.log(`Inserted affiliate oid = ${affiliateOid}`);

            // Re-read it, change a field, and write the whole object back.
            const getResponse = await new Promise((resolve, reject) => {
                affiliateApi.getAffiliate(affiliateOid, {}, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });
            const existing = getResponse.affiliate;
            existing.company_name = "Updated Company Name LLC";

            const updateResponse = await new Promise((resolve, reject) => {
                affiliateApi.updateAffiliate(affiliateOid, existing, {}, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });
            const updated = updateResponse.affiliate;
            console.log(`Updated affiliate oid = ${updated.affiliate_oid}`);
            console.log(`  Company is now: ${updated.company_name}`);
        } catch (error) {
            console.error("Error:", error);
        }
    }
}

// Optional: If you want to call the method
// UpdateAffiliate.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **affiliate_oid** | **Number**| The affiliate oid to update. | 
 **affiliate** | [**Affiliate**](Affiliate.md)| Affiliate to update | 
 **_expand** | **String**| The object expansion to perform on the result.  See documentation for examples | [optional] 

### Return type

[**AffiliateResponse**](AffiliateResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json

