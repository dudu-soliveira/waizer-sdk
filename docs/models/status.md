# Status

Current job status.

## Example Usage

```typescript
import { Status } from "@waizer/sdk/models";

let value: Status = "pending";
```

## Values

This is an open enum. Unrecognized values will be captured as the `Unrecognized<string>` branded type.

```typescript
"pending" | "running" | "completed" | "failed" | Unrecognized<string>
```