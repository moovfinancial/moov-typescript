# RTADeclineReason

Why a card authorization was declined. Some reasons can only come from Moov,
while others can come from either the integrator or Moov.

## Example Usage

```typescript
import { RTADeclineReason } from "@moovio/sdk/models/components";

let value: RTADeclineReason = "cvv-mismatch";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"invalid-card" | "expired-card" | "cryptogram-failed" | "cvv-mismatch" | "incorrect-pin" | "pin-tries-exceeded" | "card-closed" | "card-paused" | "lost-card" | "stolen-card" | "sanctions-match" | "insufficient-funds" | "exceeds-amount-limit" | "exceeds-frequency-limit" | "transaction-not-permitted" | "merchant-blocked" | "suspected-fraud" | "avs-mismatch" | "account-closed" | "do-not-honor" | "stop-payment" | "revoke-merchant-authorization" | "revoke-all-authorizations" | "other" | Unrecognized<string>
```