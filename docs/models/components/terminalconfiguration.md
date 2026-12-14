# TerminalConfiguration

Describes a terminal configuration.

## Example Usage

```typescript
import { TerminalConfiguration } from "@moovio/sdk/models/components";

let value: TerminalConfiguration = {
  configuration: "Zm9vYmFyCg==",
};
```

## Fields

| Field                                                                                                                                                                                     | Type                                                                                                                                                                                      | Required                                                                                                                                                                                  | Description                                                                                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `configuration`                                                                                                                                                                           | *string*                                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                        | An opaque configuration value for the Moov Terminal SDK. Pass it to the SDK unmodified.<br/><br/>The value is sensitive and time-limited. Fetch it when needed rather than caching or logging it. |