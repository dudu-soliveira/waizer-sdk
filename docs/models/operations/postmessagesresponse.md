# PostMessagesResponse

Messages ingested successfully

## Example Usage

```typescript
import { PostMessagesResponse } from "@waizer/sdk/models/operations";

let value: PostMessagesResponse = {
  message: "Messages ingested successfully",
  count: 42,
};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            | Example                                                |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `message`                                              | *string*                                               | :heavy_check_mark:                                     | Status message describing the result of the ingestion. | Messages ingested successfully                         |
| `count`                                                | *number*                                               | :heavy_check_mark:                                     | Number of messages successfully ingested.              | 42                                                     |