# WCFMessage

## Example Usage

```typescript
import { WCFMessage } from "@waizer/sdk/models";

let value: WCFMessage = {
  threadId: "9831d5c5-f6e2-48fe-bb48-095dd1fb536e",
  type: "text/plain",
  direction: "SENT",
  content: "My name is John Doe. How can I assist you?",
  agentId: "support@waizer.ai",
  timestamp: new Date("2025-09-10T10:39:44Z"),
  metadata: null,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   | Example                                                                                       |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `threadId`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | Unique identifier of the thread. Commonly tied to a user.                                     | 9831d5c5-f6e2-48fe-bb48-095dd1fb536e                                                          |
| `type`                                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | Original message's MIME Type.                                                                 | text/plain                                                                                    |
| `direction`                                                                                   | [models.Direction](../models/direction.md)                                                    | :heavy_check_mark:                                                                            | Indicates whether the message was sent by the agent or received from the user.                | SENT                                                                                          |
| `content`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | The actual content of the message.                                                            | My name is John Doe. How can I assist you?                                                    |
| `agentId`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | An identifier for the agent the user is interacting with.                                     | support@waizer.ai                                                                             |
| `timestamp`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | A timestamp representing when the message was sent or received (ISO 8601).                    | 2025-09-10 10:39:44 +0000 UTC                                                                 |
| `metadata`                                                                                    | [models.Metadata](../models/metadata.md)                                                      | :heavy_minus_sign:                                                                            | Used to flag special information about the message.                                           |                                                                                               |