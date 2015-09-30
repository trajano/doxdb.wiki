# Import / Export

## Data File format

One Multipart MIME encoded file per DOX.

The content of the main document is `application/json` format and the meta data for it is in the MIME Headers.

## Headers

| Header | Description | Location |
|--------|-------------|----------|
| `Message-ID` | Maps to the DoxID | Main |
| `Created-On` | Maps to the `CreatedOn` field | Main/OOB |
| `Created-By` | Maps to the `CreatedBy` field | Main/OOB |
| `Last-Updated-On` | | Main/OOB |
| `Last-Updated-By` | | Main/OOB |
| `Collection-Schema` | | Main |
| `Collection-Schema-Version` | | Main |
| `Content-Type` | Should be `application/json` for the main content and `application/octet-stream` for the OOB | Main/OOB |
| `Content-ID` | Only applies to the OOB data.  This maps to the `OobName` | OOB |
