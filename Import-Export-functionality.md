# Import / Export

* The import/export API is only on the EJB tier.  The REST API does not provide the functionality. It is up to custom applications to expose and secure the API.

* The import/export mechanism take in a file system path to read and write their data to.  For distributed environments it is recommended that the application API that access this functionality is either on a single node or the file system path points to a NFS/CIFS mount.

* Exports can also be done on a live system and be filtered by `lastUpdatedOn` to write to a file system that is backed up.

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

## Reference

Code that had the import and export functionality before

https://github.com/trajano/doxdb/blob/do-split-2/doxdb-core/src/main/java/net/trajano/doxdb/jdbc/JdbcDoxDAO.java