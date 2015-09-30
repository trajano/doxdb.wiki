# Import / Export

## Data File format

One Multipart MIME encoded file per DOX.

The content of the main document is `application/json` format and the meta data for it is in the MIME Headers.

## Headers

| `Message-ID` | Maps to the DoxID |
| `Content-Type` | Should be `application/json` for the main content and `application/octet-stream` for the OOB |
| `Content-ID` | Only applies to the OOB data.  This maps to the `OobName` |
