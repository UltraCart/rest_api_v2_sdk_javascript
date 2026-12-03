# UltraCartRestApiV2.BulkApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulkCancelJob**](BulkApi.md#bulkCancelJob) | **DELETE** /bulk/{object}/{job_id} | Request cancellation of a bulk job
[**bulkGenerateUploadUrl**](BulkApi.md#bulkGenerateUploadUrl) | **POST** /bulk/{object}/upload-url | Generate a presigned upload URL for a bulk payload
[**bulkGetJob**](BulkApi.md#bulkGetJob) | **GET** /bulk/{object}/{job_id} | Retrieve a bulk job&#39;s status and counts
[**bulkGetJobRecords**](BulkApi.md#bulkGetJobRecords) | **GET** /bulk/{object}/{job_id}/records | Paginate a bulk job&#39;s per-record results
[**bulkListJobs**](BulkApi.md#bulkListJobs) | **GET** /bulk/{object} | List bulk jobs for the calling merchant
[**bulkSubmitJob**](BulkApi.md#bulkSubmitJob) | **POST** /bulk/{object} | Submit a bulk job



## bulkCancelJob

> bulkCancelJob(object, job_id)

Request cancellation of a bulk job

Queued jobs cancel immediately (200). In-progress jobs finalize as cancelled between records (202); already-processed records stand. 


### Example

```javascript
import {bulkApi} from '../api.js';

/**
 * bulkCancelJob requests cancellation of a bulk job.
 * WARNING: this changes data.  The job stops processing and cannot be resumed.
 *
 * Parameters:
 *   object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
 *   jobId   - required.  The job id returned by bulkSubmitJob or bulkListJobs.
 *
 * Behavior:
 *   - A queued job is cancelled immediately (HTTP 200).
 *   - An in_progress job is finalized as cancelled between records (HTTP 202).  Records that were
 *     already processed are NOT rolled back; they stand.
 *   - Only queued or in_progress jobs can be cancelled.  A job that already reached a terminal
 *     status (succeeded, partial_success, failed, cancelled) cannot be cancelled.
 *
 * There is no response body.  Call bulkGetJob afterwards to confirm the job reached 'cancelled'.
 */
export class BulkCancelJob {
    static async execute() {
        const objectType = 'customer';
        // Replace with the id of a queued or in_progress job.  Find one with bulkListJobs.js using status 'queued'.
        const jobId = 'uc-bulk-134c10e4f8a8406d819ea39de246298c';

        try {
            await new Promise((resolve, reject) => {
                bulkApi.bulkCancelJob(objectType, jobId, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });

            console.log(`Cancellation requested for job ${jobId}`);
        } catch (error) {
            console.error('Error cancelling bulk job:', error);
        }
    }
}

// Optional: If you want to call the method
// BulkCancelJob.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **String**| Object type | 
 **job_id** | **String**| The bulk job id | 

### Return type

null (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulkGenerateUploadUrl

> BulkUploadUrlResponse bulkGenerateUploadUrl(object)

Generate a presigned upload URL for a bulk payload

Returns a presigned S3 PUT URL the merchant uploads NDJSON to, plus the s3_key to pass to submit. 


### Example

```javascript
import {bulkApi} from '../api.js';

/**
 * bulkGenerateUploadUrl is step one of every bulk job.  It returns a presigned S3 PUT URL that you
 * upload your NDJSON payload to, plus the s3_key you pass to bulkSubmitJob afterwards.
 *
 * Parameters:
 *   object  - required.  The bulk object type the payload will contain: 'order' or 'customer'.
 *
 * Response fields:
 *   upload_url   - presigned S3 URL.  Upload with a plain HTTP PUT (Content-Type: application/x-ndjson).
 *                  The URL carries its own auth, so the PUT does NOT go through the SDK.
 *   s3_key       - opaque reference to pass back as BulkJobRequest.s3_key on bulkSubmitJob.
 *   expires_at   - the upload URL stops working after this time.
 *   max_records  - the most NDJSON lines a single job may contain.
 *
 * The payload is NDJSON: one minified JSON object per line, LF separated, UTF-8, no array wrapper.
 * Each line also carries a top-level _merchant_record_id used for de-duplication.
 *
 * Calling this endpoint does not change any data, but it does issue a new upload slot each time.
 * See bulkImportOrders.js and bulkUpsertCustomers.js for the complete upload, submit and poll flow.
 */
export class BulkGenerateUploadUrl {
    static async execute() {
        const objectType = 'customer';

        try {
            const response = await new Promise((resolve, reject) => {
                bulkApi.bulkGenerateUploadUrl(objectType, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });

            console.log(`upload_url=${response.upload_url}`);
            console.log(`s3_key=${response.s3_key}`);
            console.log(`expires_at=${response.expires_at}`);
            console.log(`max_records=${response.max_records}`);
        } catch (error) {
            console.error('Error generating bulk upload url:', error);
        }
    }
}

// Optional: If you want to call the method
// BulkGenerateUploadUrl.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **String**| Object type | 

### Return type

[**BulkUploadUrlResponse**](BulkUploadUrlResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulkGetJob

> BulkJobResponse bulkGetJob(object, job_id)

Retrieve a bulk job&#39;s status and counts


### Example

```javascript
import {bulkApi} from '../api.js';

/**
 * bulkGetJob retrieves a single bulk job's status and record counts.  This is a read-only call
 * and is what you poll after bulkSubmitJob until the job reaches a terminal status.
 *
 * Parameters:
 *   object  - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
 *   jobId   - required.  The job id returned by bulkSubmitJob or bulkListJobs.
 *
 * Job status values: queued, in_progress, succeeded, partial_success, failed, cancelled.
 * The last four are terminal.  queue_position is only populated for queued jobs.
 * results_summary_url is a short-lived presigned link to the per-record results file once the
 * job has finished.  Use bulkGetJobRecords to page through results through the API instead.
 *
 * Bulk endpoints have their own rate-limit bucket, so polling does not consume your normal REST
 * budget, but please still poll politely (every few seconds).
 */
export class BulkGetJob {
    static async execute() {
        const objectType = 'customer';
        const jobId = 'uc-bulk-134c10e4f8a8406d819ea39de246298c'; // replace with your own job id (see bulkListJobs.js)

        try {
            const response = await new Promise((resolve, reject) => {
                bulkApi.bulkGetJob(objectType, jobId, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });

            const job = response.bulk_job;
            console.log(`Job ${job.job_id} (${job.object} ${job.operation})`);
            console.log(`  status=${job.status}`);
            console.log(`  submitted_at=${job.submitted_at} started_at=${job.started_at} completed_at=${job.completed_at}`);
            console.log(`  total=${job.total_records} processed=${job.processed_records} success=${job.success_count} failed=${job.fail_count} duplicate=${job.duplicate_count}`);
            if (job.status === 'queued') {
                console.log(`  queue_position=${job.queue_position}`);
            }
            if (job.error_code) {
                console.log(`  error_code=${job.error_code}`);
            }
        } catch (error) {
            console.error('Error getting bulk job:', error);
        }
    }
}

// Optional: If you want to call the method
// BulkGetJob.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **String**| Object type | 
 **job_id** | **String**| The bulk job id | 

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulkGetJobRecords

> BulkRecordsResponse bulkGetJobRecords(object, job_id, opts)

Paginate a bulk job&#39;s per-record results


### Example

```javascript
import {bulkApi} from '../api.js';

/**
 * bulkGetJobRecords pages through the per-record results of a bulk job.  This is a read-only call.
 *
 * Parameters:
 *   object       - required.  The bulk object type the job was submitted under: 'order' or 'customer'.
 *   jobId        - required.  The job id returned by bulkSubmitJob or bulkListJobs.
 *   opts.status  - optional.  Filter by per-record result status: success, failed or duplicate.
 *   opts.cursor  - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
 *   opts.limit   - optional.  Page size (default 100, max 1000).
 *
 * Each BulkRecord reports the NDJSON line_number, your merchant_record_id, the record status,
 * the UltraCart id it landed as (uc_id), and for upsert jobs the action taken (inserted or updated).
 * Failed records carry an error_code and error_message.
 *
 * The most common use is listing only the failed records so they can be fixed and resubmitted.
 * A job with no matching records returns an empty records list.  That is a success, not an error.
 */
export class BulkGetJobRecords {
    static async execute() {
        const objectType = 'customer';
        const jobId = 'uc-bulk-134c10e4f8a8406d819ea39de246298c'; // replace with your own job id (see bulkListJobs.js)

        try {
            let cursor;
            do {
                const opts = {limit: 100};
                // opts.status = 'failed'; // optional: only show failed records
                if (cursor) opts.cursor = cursor;

                const response = await new Promise((resolve, reject) => {
                    bulkApi.bulkGetJobRecords(objectType, jobId, opts, function (error, data, response) {
                        if (error) {
                            reject(error);
                        } else {
                            resolve(data);
                        }
                    });
                });

                for (const record of response.records || []) {
                    console.log(`line ${record.line_number} [${record.merchant_record_id}] status=${record.status} action=${record.action} uc_id=${record.uc_id}`);
                    if (record.error_code) {
                        console.log(`    ${record.error_code}: ${record.error_message}`);
                    }
                }

                cursor = response.next_cursor;
            } while (cursor);

            console.log(`Done listing records for job ${jobId}`);
        } catch (error) {
            console.error('Error getting bulk job records:', error);
        }
    }
}

// Optional: If you want to call the method
// BulkGetJobRecords.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **String**| Object type | 
 **job_id** | **String**| The bulk job id | 
 **status** | **String**| Filter by per-record result status (success, failed, duplicate) | [optional] 
 **cursor** | **String**| Opaque pagination cursor | [optional] 
 **limit** | **Number**| Page size (default 100, max 1000) | [optional] 

### Return type

[**BulkRecordsResponse**](BulkRecordsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulkListJobs

> BulkJobsResponse bulkListJobs(object, opts)

List bulk jobs for the calling merchant


### Example

```javascript
import {bulkApi} from '../api.js';

/**
 * bulkListJobs lists the bulk jobs submitted by the calling merchant for one object type.
 * This is a read-only call.
 *
 * Parameters:
 *   object       - required.  The bulk object type: 'order' or 'customer'.
 *   opts.status  - optional.  Filter by job status: queued, in_progress, succeeded, partial_success,
 *                  failed or cancelled.
 *   opts.cursor  - optional.  Opaque pagination cursor.  Pass the next_cursor from the previous page.
 *   opts.limit   - optional.  Page size (default 100, max 1000).
 *
 * Each BulkJob carries its job_id, status, operation (insert or upsert) and the record counts
 * (total_records, processed_records, success_count, fail_count, duplicate_count).  A merchant may
 * only have one active job at a time; additional submissions queue and report a queue_position.
 *
 * A merchant with no bulk jobs gets back an empty bulk_jobs list.  That is a success, not an error.
 */
export class BulkListJobs {
    static async execute() {
        const objectType = 'customer';

        try {
            let cursor;
            do {
                const opts = {limit: 100};
                // opts.status = 'succeeded'; // optional status filter
                if (cursor) opts.cursor = cursor;

                const response = await new Promise((resolve, reject) => {
                    bulkApi.bulkListJobs(objectType, opts, function (error, data, response) {
                        if (error) {
                            reject(error);
                        } else {
                            resolve(data);
                        }
                    });
                });

                for (const job of response.bulk_jobs || []) {
                    console.log(`${job.job_id} status=${job.status} operation=${job.operation} submitted_at=${job.submitted_at}`);
                    console.log(`    total=${job.total_records} processed=${job.processed_records} success=${job.success_count} failed=${job.fail_count} duplicate=${job.duplicate_count}`);
                }

                cursor = response.next_cursor;
            } while (cursor);
        } catch (error) {
            console.error('Error listing bulk jobs:', error);
        }
    }
}

// Optional: If you want to call the method
// BulkListJobs.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **String**| Object type | 
 **status** | **String**| Filter by job status | [optional] 
 **cursor** | **String**| Opaque pagination cursor | [optional] 
 **limit** | **Number**| Page size (default 100, max 1000) | [optional] 

### Return type

[**BulkJobsResponse**](BulkJobsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## bulkSubmitJob

> BulkJobResponse bulkSubmitJob(object, bulk_job)

Submit a bulk job

Submits a job referencing a previously uploaded NDJSON object. One active job per merchant; additional submissions queue. The bulk surface is write-only (insert / upsert); it has no bulk read or export operation. 


### Example

```javascript
import {bulkApi} from '../api.js';
import {BulkJobRequest} from 'ultra_cart_rest_api_v2';

/**
 * bulkSubmitJob submits a bulk job that processes an NDJSON file you already uploaded.
 * WARNING: this changes data.  Every line in the uploaded file is inserted (or upserted) as a real record.
 *
 * Parameters:
 *   object   - required.  The bulk object type: 'order' or 'customer'.
 *   bulkJob  - required.  A BulkJobRequest with:
 *       s3_key          - required.  The s3_key returned by bulkGenerateUploadUrl, after you have PUT
 *                         your NDJSON to the matching upload_url.
 *       operation       - 'insert' (create only, the default) or 'upsert' (create or replace).
 *                         upsert is currently supported for 'customer' only; upsert on 'order' is a 400.
 *       webhook_url     - optional.  UltraCart POSTs to this URL once when the job completes.
 *       webhook_secret  - optional.  Echoed in the completion POST's Authorization header.
 *
 * Only one job per merchant is active at a time.  Additional submissions queue and report a
 * queue_position.  Poll bulkGetJob until the status is succeeded, partial_success, failed or
 * cancelled, then use bulkGetJobRecords to review per-record results.
 *
 * The bulk surface is write-only.  There is no bulk read or export operation.
 * See bulkImportOrders.js and bulkUpsertCustomers.js for the complete upload, submit and poll flow.
 */
export class BulkSubmitJob {
    static async execute() {
        const objectType = 'customer';

        // The s3_key comes from bulkGenerateUploadUrl.  Upload your NDJSON to its upload_url first.
        const s3Key = 'REPLACE_WITH_S3_KEY_FROM_BULK_GENERATE_UPLOAD_URL';

        const bulkJobRequest = new BulkJobRequest();
        bulkJobRequest.s3_key = s3Key;
        bulkJobRequest.operation = 'insert';
        // bulkJobRequest.webhook_url = 'https://example.com/hooks/bulk'; // optional completion POST
        // bulkJobRequest.webhook_secret = 'my-shared-secret';            // optional

        try {
            const response = await new Promise((resolve, reject) => {
                bulkApi.bulkSubmitJob(objectType, bulkJobRequest, function (error, data, response) {
                    if (error) {
                        reject(error);
                    } else {
                        resolve(data);
                    }
                });
            });

            const job = response.bulk_job;
            console.log(`Submitted job ${job.job_id} status=${job.status} operation=${job.operation}`);
            if (job.status === 'queued') {
                console.log(`  queue_position=${job.queue_position}`);
            }
        } catch (error) {
            console.error('Error submitting bulk job:', error);
        }
    }
}

// Optional: If you want to call the method
// BulkSubmitJob.execute().then(() => {}).catch(error => console.error(error));
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **object** | **String**| Object type | 
 **bulk_job** | [**BulkJobRequest**](BulkJobRequest.md)| Bulk job submission | 

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json

