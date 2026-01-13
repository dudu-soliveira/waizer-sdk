# Jobs

## Overview

Create and monitor analysis jobs.

### Available Operations

* [get](#get) - Get job details
* [create](#create) - Create new job

## get

Retrieves the details and status of a job.

    Scope: jobs:read

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getJob" method="get" path="/jobs/{projectId}" -->
```typescript
import { Waizer } from "@waizer/sdk";

const waizer = new Waizer({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await waizer.jobs.get({
    projectId: "cmk4s",
    jobId: "aeb76972-ebf7-47ee-89a3-57ae5b8bf0f0",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { WaizerCore } from "@waizer/sdk/core.js";
import { jobsGet } from "@waizer/sdk/funcs/jobsGet.js";

// Use `WaizerCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const waizer = new WaizerCore({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await jobsGet(waizer, {
    projectId: "cmk4s",
    jobId: "aeb76972-ebf7-47ee-89a3-57ae5b8bf0f0",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("jobsGet failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetJobRequest](../../models/operations/getjobrequest.md)                                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.Job](../../models/job.md)\>**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.BadRequestError     | 400                        | application/json           |
| errors.UnauthorizedError   | 401                        | application/json           |
| errors.NotFoundError       | 404                        | application/json           |
| errors.InternalServerError | 500                        | application/json           |
| errors.WaizerDefaultError  | 4XX, 5XX                   | \*/\*                      |

## create

Triggers a new ingestion process for the API integration of the project.

    Scope: jobs:write

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createJob" method="post" path="/jobs/{projectId}" -->
```typescript
import { Waizer } from "@waizer/sdk";

const waizer = new Waizer({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await waizer.jobs.create({
    projectId: "cmk4s",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { WaizerCore } from "@waizer/sdk/core.js";
import { jobsCreate } from "@waizer/sdk/funcs/jobsCreate.js";

// Use `WaizerCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const waizer = new WaizerCore({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await jobsCreate(waizer, {
    projectId: "cmk4s",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("jobsCreate failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateJobRequest](../../models/operations/createjobrequest.md)                                                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.CreateJobResponse](../../models/operations/createjobresponse.md)\>**

### Errors

| Error Type                  | Status Code                 | Content Type                |
| --------------------------- | --------------------------- | --------------------------- |
| errors.UnauthorizedError    | 401                         | application/json            |
| errors.NotFoundError        | 404                         | application/json            |
| errors.TooManyRequestsError | 429                         | application/json            |
| errors.InternalServerError  | 500                         | application/json            |
| errors.WaizerDefaultError   | 4XX, 5XX                    | \*/\*                       |