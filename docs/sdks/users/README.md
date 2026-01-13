# Users

## Overview

Manage company users and roles.

### Available Operations

* [list](#list) - List organization users
* [add](#add) - Add user to organization
* [updateRole](#updaterole) - Update user role
* [delete](#delete) - Remove user from organization
* [getByEmail](#getbyemail) - Get user by email

## list

Lists all users from the organization.

    Scope: users:read

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getOrganizationUsers" method="get" path="/users" -->
```typescript
import { Waizer } from "@waizer/sdk";

const waizer = new Waizer({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await waizer.users.list();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { WaizerCore } from "@waizer/sdk/core.js";
import { usersList } from "@waizer/sdk/funcs/usersList.js";

// Use `WaizerCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const waizer = new WaizerCore({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await usersList(waizer);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("usersList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.User[]](../../models/.md)\>**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.UnauthorizedError   | 401                        | application/json           |
| errors.InternalServerError | 500                        | application/json           |
| errors.WaizerDefaultError  | 4XX, 5XX                   | \*/\*                      |

## add

Adds a new user to the organization. Sends an invitation email.

    Scope: users:write

### Example Usage

<!-- UsageSnippet language="typescript" operationID="addUserToOrganization" method="post" path="/users" -->
```typescript
import { Waizer } from "@waizer/sdk";

const waizer = new Waizer({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await waizer.users.add({
    email: "johndoe@example.com",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { WaizerCore } from "@waizer/sdk/core.js";
import { usersAdd } from "@waizer/sdk/funcs/usersAdd.js";

// Use `WaizerCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const waizer = new WaizerCore({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await usersAdd(waizer, {
    email: "johndoe@example.com",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("usersAdd failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.AddUserToOrganizationRequest](../../models/operations/addusertoorganizationrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.AddUserToOrganizationResponse](../../models/operations/addusertoorganizationresponse.md)\>**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.BadRequestError     | 400                        | application/json           |
| errors.UnauthorizedError   | 401                        | application/json           |
| errors.ConflictError       | 409                        | application/json           |
| errors.InternalServerError | 500                        | application/json           |
| errors.WaizerDefaultError  | 4XX, 5XX                   | \*/\*                      |

## updateRole

Updates the role of a user in the organization.

    Scope: users:write

### Example Usage

<!-- UsageSnippet language="typescript" operationID="updateUserRole" method="patch" path="/users/{userId}" -->
```typescript
import { Waizer } from "@waizer/sdk";

const waizer = new Waizer({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  await waizer.users.updateRole({
    userId: "cmk46vbto00002a6g3gzx6l0",
    body: {
      role: "member",
    },
  });


}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { WaizerCore } from "@waizer/sdk/core.js";
import { usersUpdateRole } from "@waizer/sdk/funcs/usersUpdateRole.js";

// Use `WaizerCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const waizer = new WaizerCore({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await usersUpdateRole(waizer, {
    userId: "cmk46vbto00002a6g3gzx6l0",
    body: {
      role: "member",
    },
  });
  if (res.ok) {
    const { value: result } = res;
    
  } else {
    console.log("usersUpdateRole failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdateUserRoleRequest](../../models/operations/updateuserrolerequest.md)                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<void\>**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.BadRequestError     | 400                        | application/json           |
| errors.UnauthorizedError   | 401                        | application/json           |
| errors.NotFoundError       | 404                        | application/json           |
| errors.InternalServerError | 500                        | application/json           |
| errors.WaizerDefaultError  | 4XX, 5XX                   | \*/\*                      |

## delete

Removes a user from the organization. Cannot remove the last admin.

    Scope: users:write

### Example Usage

<!-- UsageSnippet language="typescript" operationID="removeUserFromOrganization" method="delete" path="/users/{userId}" -->
```typescript
import { Waizer } from "@waizer/sdk";

const waizer = new Waizer({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  await waizer.users.delete({
    userId: "cmk46vbto00002a6g3gzx6l0",
  });


}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { WaizerCore } from "@waizer/sdk/core.js";
import { usersDelete } from "@waizer/sdk/funcs/usersDelete.js";

// Use `WaizerCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const waizer = new WaizerCore({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await usersDelete(waizer, {
    userId: "cmk46vbto00002a6g3gzx6l0",
  });
  if (res.ok) {
    const { value: result } = res;
    
  } else {
    console.log("usersDelete failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RemoveUserFromOrganizationRequest](../../models/operations/removeuserfromorganizationrequest.md)                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<void\>**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.BadRequestError     | 400                        | application/json           |
| errors.UnauthorizedError   | 401                        | application/json           |
| errors.NotFoundError       | 404                        | application/json           |
| errors.InternalServerError | 500                        | application/json           |
| errors.WaizerDefaultError  | 4XX, 5XX                   | \*/\*                      |

## getByEmail

Finds a user in the organization by their email address.

    Scope: users:read

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getUserByEmail" method="get" path="/users/by-email/{email}" -->
```typescript
import { Waizer } from "@waizer/sdk";

const waizer = new Waizer({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await waizer.users.getByEmail({
    email: "johndoe@example.com",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { WaizerCore } from "@waizer/sdk/core.js";
import { usersGetByEmail } from "@waizer/sdk/funcs/usersGetByEmail.js";

// Use `WaizerCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const waizer = new WaizerCore({
  apiKeyAuth: process.env["WAIZER_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await usersGetByEmail(waizer, {
    email: "johndoe@example.com",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("usersGetByEmail failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetUserByEmailRequest](../../models/operations/getuserbyemailrequest.md)                                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.User](../../models/user.md)\>**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.UnauthorizedError   | 401                        | application/json           |
| errors.NotFoundError       | 404                        | application/json           |
| errors.InternalServerError | 500                        | application/json           |
| errors.WaizerDefaultError  | 4XX, 5XX                   | \*/\*                      |