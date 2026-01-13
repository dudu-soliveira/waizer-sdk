# Job

## Example Usage

```typescript
import { Job } from "@waizer/sdk/models";

let value: Job = {
  id: "aeb76972-ebf7-47ee-89a3-57ae5b8bf0f0",
  status: "pending",
  progress: 0,
  startedAt: new Date("2026-01-01T00:00:00Z"),
  error: null,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | Unique identifier of the job.                                                                 | aeb76972-ebf7-47ee-89a3-57ae5b8bf0f0                                                          |
| `status`                                                                                      | [models.Status](../models/status.md)                                                          | :heavy_check_mark:                                                                            | Current job status.                                                                           | pending                                                                                       |
| `progress`                                                                                    | *number*                                                                                      | :heavy_check_mark:                                                                            | Progress percentage from 0 to 100.                                                            | 0                                                                                             |
| `startedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | Timestamp when the job started.                                                               | 2026-01-01 00:00:00 +0000 UTC                                                                 |
| `error`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | Error message if the job failed.                                                              | <nil>                                                                                         |