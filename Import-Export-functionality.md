# Import / Export

* The import/export API is only on the EJB tier.  The REST API does not provide the functionality. It is up to custom applications to expose and secure the API.

* The import/export mechanism take in a file system path to read and write their data to.  For distributed environments it is recommended that the application API that access this functionality is either on a single node or the file system path points to a NFS/CIFS mount.

* Exports can also be done on a live system and be filtered by `lastUpdatedOn` to write to a file system that is backed up.

* Exports use the following convention where `[..]` represents two characters of the doxid

`[collectionName]/[..]/[..]/[..]/[doxid].dox`

* Imports will commit per *n* dox.

* Imports have to run within the container in order to ensure the onCreate events get executed.

* The imports will go in the order of the file names in the folder.  So if there's dependencies between the collections during the onCreate, the collectionName needs to be changed accordingly.

## Alternative thoughts

* Allow for REST API and control access using the `AccessControl` interface.  Probably not because JAX-RS does not support streaming input as part of the standard.  However, this can still work for exports as it supports streaming output.

* Allow for Servlet API and control access using the `AccessControl` interface.  Doable and probably limit it for just the import.  Uploading a file over HTTP is very inefficient, instead just provide some sort of code to load the data via the file system.  Perhaps have a web service that takes as input a local file system folder and load the contents from there.

* Import will wipe out all data before import or at least require the tables to be empty first?  Probably safer that way otherwise we'd have to deal with merging of data.

* Create a new table called `DoxFile` which is meant to store files for download.  In which case the exports would be done using ZIP files.  However we need to address the notion that we have a limit on the size of a LOB.  Probably not going to do this as JPA does not provide a streaming API and will drain the memory.

* Import will only do dox and doxoob tables and perhaps the lookup and search indexing, but will not do the onCreate operations?  onCreate would really require an EJB Container and customizations.  However, the logic to deal with it may vary dramatically between applications.  

* Import to be done using an import endpoint, one dox at a time.  This will allow executing the onCreate method if needed.

* It will be done using command line and run using EclipseLink as the JPA provider.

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
| *fileName* | This maps to the `OobName` or the 'DoxID' | Main/OOB |

## Reference

Code that had the import and export functionality before

https://github.com/trajano/doxdb/blob/do-split-2/doxdb-core/src/main/java/net/trajano/doxdb/jdbc/JdbcDoxDAO.java