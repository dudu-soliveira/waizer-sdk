# AddUserToOrganizationRequest

## Example Usage

```typescript
import { AddUserToOrganizationRequest } from "@waizer/sdk/models/operations";

let value: AddUserToOrganizationRequest = {
  email: "johndoe@example.com",
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  | Example                                                                                      |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `email`                                                                                      | *string*                                                                                     | :heavy_check_mark:                                                                           | Email address of the user.                                                                   | johndoe@example.com                                                                          |
| `role`                                                                                       | [operations.AddUserToOrganizationRole](../../models/operations/addusertoorganizationrole.md) | :heavy_minus_sign:                                                                           | Role of the user within the organization.                                                    | member                                                                                       |