# DoxDB Data Dictionary

The purpose of this document is to define the names of the data elements used in DoxDB to provide a consistent naming convention for the API.

## Objectives

Use MongoDB as the API basis.  DoxDB is close to MongoDB in terms of use.

## API Dictionary

Note elements that are *italicized* should not be used in the API.  The proper term will be referred.

### Collection

A group of related documents.  This would have a set of *Collection Schema* associated with it

### Collection Name

`varchar(32)`

Name of the collection.

### Collection Schema

A JSON Schema that is associated with *Collection*.  There is always a *current version* of the Collection Schema associated with a *Collection*

### Collection Schema Version

`integer`

A version number for the schema.

### *Collection Version*

see *Collection Schema Version*

### Content

Represents the user visible data for a specific `Dox` record.

### Dox

Represents a single document record consisting of meta data and content.

### Dox ID

`char(32)`

Unique business key for the `Dox` records.  When used as a variable name use `doxId`, when used as a description use `Dox ID`.  The class is `DoxID`  

It consists of a fixed number of characters from the set `0123456789abcdefghijklmnopqrstuvwxyz` (all numbers and lower case characters).  This allows file names based on the Dox ID to work in any file system including case insensitive ones.

### Dox Record ID

`long`

This is the primary key for the `Dox` table.  When referring to a `Dox` record key in the data structures where a more descriptive name is not available, use `doxRecordId`

### Index (v)

Adds records to the ElasticSearch data along with the `DoxUniqueLookup` entity.

### Index View

A represents a transformation of the *Content* that is stored in the index for searches.

### Lookup Key

`varchar(128)`

For a given `Dox` record, this key allows for queries against an application specific lookup calculations against a specific *Collection*

    @UniqueConstraint(columnNames = {"collection", "key"})

*This may create migration issues.*

### Lookup Name

`varchar(32)`

Name of the lookup, found in the `DoxUnique` entity or `DoxLookup` entity.

### *Name*

see *Collection Name*, *Lookup Name*, *Oob Name*

`varchar(32)`

Do not use this as a field name.

### Primary key

Primary keys in DoxDB will be `long` values.  These are meant to be internal and not exposed outside the internal implementation.  The `DoxID` is what is exposed to the API.  Primary keys will always have the `id` variable name.

### *Schema Version*

see *Collection Schema Version*

### Tombstone

This can be thought of as the recycling bin for the `Dox` records.  For audit purposes, records that have been physically deleted from the `Dox` tables are copied to the `DoxTombstone` table before being deleted.

### *Type*

see *Collection*

### Unique Lookup key

see *Lookup key*

### Unique Lookup Name

see *Lookup Name*

### *Unique Name*

see *Lookup Name*

### Version

`integer`

Optimistic locking version.  Only used in JPA entities.

## External Data Dictionary
* JSON Schema
* JPA Entity
* XML Schema

