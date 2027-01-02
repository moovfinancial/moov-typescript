# SigningDigestStatus

Registration status of a signing digest.

- `pending`: In production, MyPinPad (MPP) has not confirmed the digest yet. Moov confirms digests with MPP manually.
- `registered`: MPP confirmed the digest, or the application is in sandbox, where no confirmation applies. Sandbox digests are registered immediately at creation and when added.

## Example Usage

```typescript
import { SigningDigestStatus } from "@moovio/sdk/models/components";

let value: SigningDigestStatus = "registered";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"undefined" | "pending" | "registered" | Unrecognized<string>
```