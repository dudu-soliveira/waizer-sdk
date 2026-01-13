# Metadata

Used to flag special information about the message.

## Example Usage

```typescript
import { Metadata } from "@waizer/sdk/models";

let value: Metadata = {
  error: "Failed to deliver message due to network error.",
  humanAssigneeId: "john.doe@waizer.ai",
};
```

## Fields

| Field                                                                                                                                                    | Type                                                                                                                                                     | Required                                                                                                                                                 | Description                                                                                                                                              | Example                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `error`                                                                                                                                                  | *string*                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                       | Specify that a message contains a platform specific error. Should be a description of said error. Can only be used for messages whose direction is SENT. | Failed to deliver message due to network error.                                                                                                          |
| `humanAssigneeId`                                                                                                                                        | *string*                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                       | Specify that a message was sent as a human handoff. Allows identifying a specific person. Can only be used for messages whose direction is SENT.         | john.doe@waizer.ai                                                                                                                                       |