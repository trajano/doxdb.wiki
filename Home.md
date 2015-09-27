# DoxDB

## Features

Note: These are already implemented.

* Works well with AngularJS `$resource`.  Just needs the mapping for the ID and *optimistic locking* version.  No need to explicitly map `PUT`, `DELETE`, or others as the defaults from AngularJS `$resource` just works.

    angular.module('doxdb',['ngResource'])
        .factory('DoxDBhorse', function($resource) {
            return $resource('/V1/horse/:id?v=:version', {
                'id':'@_id',
                'version':'@_version'
            });
        })

* For those too lazy to write the code above for each collection, the API also allows `<script src="/module.js"></script>` that can be included in the HTML that will create the code automatically for you.

* Uses *optimistic locking* to allow proper transaction management, and has full ACID transactions rather than [Eventual Consistency][1]'s *last writer wins* approach.  This allows it to work with other XA data sources such as supplementary databases, JMS queues, Web Services or JCA mainframe connections that are more prevalent in enterprises and provides consistency for financial transactions.

* JSON based hierarchical data support which allows developers to focus on capturing complex form data without having to manage database relationships.

* Data is not meant to be free-form, instead data is validated using [JSON schemas][2].

* Configuration of schemas and collections are done through XML and JSON schema files.  The configuration itself is not stored on the database, but is part of the application.  This simplifies upgrades because configuration is part of the application rather than needing to be dealt with by data migration scripts.

* Unique constraints can be defined on the schemas.

* Simple non-unique index lookups can be defined and performed.

* Complex searches including those that span collections utilize ElasticSearch for performance and richness of query language.

[1]: https://en.wikipedia.org/wiki/Eventual_consistency
[2]: http://json-schema.org/