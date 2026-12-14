# TransferDestination

## Example Usage

```typescript
import { TransferDestination } from "@moovio/sdk/models/components";

let value: TransferDestination = {
  paymentMethodID: "<id>",
  paymentMethodType: "push-to-card",
  account: {
    accountID: "<id>",
    email: "Jaeden92@yahoo.com",
    displayName: "Pearlie_Tromp70",
  },
  card: {
    cardID: "01234567-89ab-cdef-0123-456789abcdef",
    fingerprint:
      "9948962d92a1ce40c9f918cd9ece3a22bde62fb325a2f1fe2e833969de672ba3",
    brand: "Visa",
    cardType: "credit",
    lastFourCardNumber: "<value>",
    bin: "<value>",
    expiration: {
      month: "01",
      year: "21",
    },
    billingAddress: {
      addressLine1: "123 Main Street",
      addressLine2: "Apt 302",
      city: "Boulder",
      stateOrProvince: "CO",
      postalCode: "80301",
      country: "US",
    },
    cardVerification: {
      cvv: "match",
      addressLine1: "match",
      postalCode: "match",
      accountName: {
        firstName: "match",
        lastName: "match",
        middleName: "match",
        fullName: "match",
      },
    },
    cardAccountUpdater: {
      updatedOn: new Date("2024-05-06T12:20:38.184Z"),
      updateType: "number-update",
    },
    domesticPushToCard: "standard",
    domesticPullFromCard: "supported",
  },
  achDetails: {
    traceNumber: "124782618117",
    companyEntryDescription: "Gym dues",
    originatingCompanyName: "Whole Body Fit",
    debitHoldPeriod: "2-days",
  },
  applePay: {
    brand: "Visa",
    cardType: "credit",
    cardDisplayName: "Visa 1256",
    fingerprint:
      "9948962d92a1ce40c9f918cd9ece3a22bde62fb325a2f1fe2e833969de672ba3",
    expiration: {
      month: "01",
      year: "21",
    },
    dynamicLastFour: "<value>",
    issuerCountry: "US",
  },
  googlePay: {
    tokenID: "dcd471ec-7d5c-4016-865c-1e78c733bea2",
    brand: "Visa",
    cardType: "credit",
    cardDisplayName: "7419",
    fingerprint:
      "9948962d92a1ce40c9f918cd9ece3a22bde62fb325a2f1fe2e833969de672ba3",
    expiration: {
      month: "01",
      year: "21",
    },
    dynamicLastFour: "7419",
    issuerCountry: "US",
    authMethod: "PAN_ONLY",
  },
  cardDetails: {
    dynamicDescriptor: "WhlBdy *Yoga 11-12",
    feeProgram:
      "Visa Signature and Visa Infinite (Spend not-qualified) Product 1",
  },
};
```

## Fields

| Field                                                                                                                                                                                                                                                                  | Type                                                                                                                                                                                                                                                                   | Required                                                                                                                                                                                                                                                               | Description                                                                                                                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `paymentMethodID`                                                                                                                                                                                                                                                      | *string*                                                                                                                                                                                                                                                               | :heavy_check_mark:                                                                                                                                                                                                                                                     | N/A                                                                                                                                                                                                                                                                    |
| `paymentMethodType`                                                                                                                                                                                                                                                    | [components.TransferPaymentMethodType](../../models/components/transferpaymentmethodtype.md)                                                                                                                                                                           | :heavy_check_mark:                                                                                                                                                                                                                                                     | The payment method type that represents a payment rail and directionality                                                                                                                                                                                              |
| `account`                                                                                                                                                                                                                                                              | [components.TransferAccount](../../models/components/transferaccount.md)                                                                                                                                                                                               | :heavy_check_mark:                                                                                                                                                                                                                                                     | N/A                                                                                                                                                                                                                                                                    |
| `bankAccount`                                                                                                                                                                                                                                                          | [components.TransferPaymentMethodsBankAccount](../../models/components/transferpaymentmethodsbankaccount.md)                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                     | A bank account as contained within a payment method.                                                                                                                                                                                                                   |
| `wallet`                                                                                                                                                                                                                                                               | [components.TransferPaymentMethodsWallet](../../models/components/transferpaymentmethodswallet.md)                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                                                                     | N/A                                                                                                                                                                                                                                                                    |
| `card`                                                                                                                                                                                                                                                                 | [components.TransferPaymentMethodsCard](../../models/components/transferpaymentmethodscard.md)                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                     | A card as contained within a payment method.                                                                                                                                                                                                                           |
| `achDetails`                                                                                                                                                                                                                                                           | [components.ACHTransactionDetails](../../models/components/achtransactiondetails.md)                                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                                                     | ACH specific details about the transaction.                                                                                                                                                                                                                            |
| `applePay`                                                                                                                                                                                                                                                             | [components.ApplePayResponse](../../models/components/applepayresponse.md)                                                                                                                                                                                             | :heavy_minus_sign:                                                                                                                                                                                                                                                     | Describes an Apple Pay token on a Moov account.                                                                                                                                                                                                                        |
| `googlePay`                                                                                                                                                                                                                                                            | [components.GooglePayResponse](../../models/components/googlepayresponse.md)                                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                                                                                                     | Describes a Google Pay token on a Moov account.                                                                                                                                                                                                                        |
| `cardDetails`                                                                                                                                                                                                                                                          | [components.CardTransactionDetails](../../models/components/cardtransactiondetails.md)                                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                                                                                                                     | Card-specific details about the transaction.                                                                                                                                                                                                                           |
| ~~`rtpDetails`~~                                                                                                                                                                                                                                                       | [components.RTPTransactionDetails](../../models/components/rtptransactiondetails.md)                                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                                                     | :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.<br/><br/>  DEPRECATED: Update to API `v2026.10.00` and use `processingDetails.instantBankCredit` instead. <br/><br/>  RTP specific details about the transaction. |
| `instantBankDetails`                                                                                                                                                                                                                                                   | [components.InstantBankTransactionDetails](../../models/components/instantbanktransactiondetails.md)                                                                                                                                                                   | :heavy_minus_sign:                                                                                                                                                                                                                                                     |   Instant-bank specific details about the transaction.<br/>  <br/>  WARNING: `instantBankDetails` is removed in all future API versions. Starting with API `v2026.10.00`, use `processingDetails.instantBankCredit` instead.                                           |