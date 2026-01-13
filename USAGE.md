<!-- Start SDK Example Usage [usage] -->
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
<!-- End SDK Example Usage [usage] -->