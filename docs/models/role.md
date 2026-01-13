# Role

Role of the user within the organization.

## Example Usage

```typescript
import { Role } from "@waizer/sdk/models";

let value: Role = "member";
```

## Values

This is an open enum. Unrecognized values will be captured as the `Unrecognized<string>` branded type.

```typescript
"admin" | "member" | "viewer" | Unrecognized<string>
```