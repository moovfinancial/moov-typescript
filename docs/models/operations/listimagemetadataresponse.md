# ListImageMetadataResponse

## Example Usage

```typescript
import { ListImageMetadataResponse } from "@moovio/sdk/models/operations";

let value: ListImageMetadataResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: [
    {
      imageID: "<id>",
      publicID: "<id>",
      link: "https://api.moov.io/images/qJRAaAwwF5hmfeAFdHjIb",
      createdOn: new Date("2026-05-12T13:29:27.487Z"),
      updatedOn: new Date("2026-03-31T01:29:08.616Z"),
    },
  ],
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `headers`                                                              | Record<string, *string*[]>                                             | :heavy_check_mark:                                                     | N/A                                                                    |
| `result`                                                               | [components.ImageMetadata](../../models/components/imagemetadata.md)[] | :heavy_check_mark:                                                     | N/A                                                                    |