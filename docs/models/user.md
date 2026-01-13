# User

## Example Usage

```typescript
import { User } from "@waizer/sdk/models";

let value: User = {
  id: "cmk46vbto00002a6g3gzx6l0",
  name: "John Doe",
  email: "johndoe@example.com",
  photoUri: "https://lanky-lobster.net/",
  role: "member",
  createdAt: new Date("2025-11-25T07:20:37Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | Unique identifier of the user.                                                                | cmk46vbto00002a6g3gzx6l0                                                                      |
| `name`                                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | Full name of the user.                                                                        | John Doe                                                                                      |
| `email`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | Email address of the user.                                                                    | johndoe@example.com                                                                           |
| `photoUri`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | URL to the profile picture of the user.                                                       |                                                                                               |
| `role`                                                                                        | [models.Role](../models/role.md)                                                              | :heavy_check_mark:                                                                            | Role of the user within the organization.                                                     | member                                                                                        |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | Timestamp when the user was created.                                                          | 2025-11-25 07:20:37 +0000 UTC                                                                 |