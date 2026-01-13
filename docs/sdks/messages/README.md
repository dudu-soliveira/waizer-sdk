# Messages

## Overview

Send messages to a project.

### Available Operations

* [post](#post) - Ingest API messages

## post

Ingests an array of API messages for a project. Messages are validated and stored for later analysis.


    Scope: messages:write

### Example Usage

<!-- UsageSnippet language="typescript" operationID="postMessages" method="post" path="/messages/{projectId}" -->
```typescript
import { Waizer } from "@waizer/sdk";

const waizer = new Waizer({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await waizer.messages.post({
    projectId: "cmk4s",
    body: [
      {
        threadId: "9831d5c5-f6e2-48fe-bb48-095dd1fb536e",
        type: "text/plain",
        direction: "SENT",
        content: "My name is John Doe. How can I assist you?",
        agentId: "support@waizer.ai",
        timestamp: new Date("2025-09-10T10:39:44.000Z"),
        metadata: {
          error: "Failed to deliver message due to network error.",
          humanAssigneeId: "john.doe@waizer.ai",
        },
      },
    ],
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { WaizerCore } from "@waizer/sdk/core.js";
import { messagesPost } from "@waizer/sdk/funcs/messagesPost.js";

// Use `WaizerCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const waizer = new WaizerCore({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await messagesPost(waizer, {
    projectId: "cmk4s",
    body: [
      {
        threadId: "9831d5c5-f6e2-48fe-bb48-095dd1fb536e",
        type: "text/plain",
        direction: "SENT",
        content: "My name is John Doe. How can I assist you?",
        agentId: "support@waizer.ai",
        timestamp: new Date("2025-09-10T10:39:44.000Z"),
        metadata: {
          error: "Failed to deliver message due to network error.",
          humanAssigneeId: "john.doe@waizer.ai",
        },
      },
    ],
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("messagesPost failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PostMessagesRequest](../../models/operations/postmessagesrequest.md)                                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.PostMessagesResponse](../../models/operations/postmessagesresponse.md)\>**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.BadRequestError     | 400                        | application/json           |
| errors.UnauthorizedError   | 401                        | application/json           |
| errors.NotFoundError       | 404                        | application/json           |
| errors.InternalServerError | 500                        | application/json           |
| errors.WaizerDefaultError  | 4XX, 5XX                   | \*/\*                      |