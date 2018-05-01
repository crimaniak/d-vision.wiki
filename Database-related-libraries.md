## Other languages experience
### C++
* [ODB](http://www.codesynthesis.com/products/odb/)
* [QUINCE](http://quince-lib.com/)
* [SOCI](http://soci.sourceforge.net/)
* [sqlpp11](https://github.com/rbock/sqlpp11)

### Java
* [jOOQ](https://www.jooq.org/)
* [jdbi](http://jdbi.org/)
* [Querydsl](http://www.querydsl.com/)
* [speedment](https://github.com/speedment/speedment)
* [sql2o](http://www.sql2o.org/)

### .NET
* [LINQ](https://msdn.microsoft.com/en-us/library/bb308959.aspx)
* [Rezoom.SQL](https://github.com/rspeele/Rezoom.SQL)

## Prerequisites
* event loop
* structurize

## Layers
### Low-level SQL composing library
Most basic level, features:
* efficient incremental query building
* data binding
* dialect-aware literal quoting
* dialect-aware object name quoting

### Syntax-aware SQL composing library
More extended level with possibility to modify existing query object, add conditions etc.

```D
SelectQuery withUserInfo(SelectQuery query, int userId)
{
    return query
        .addLeftJoin("users", "userId = users.id")
        .addFields!("users.name as userName", "users.email as email");
}
```



### Abstract data schema library

Some standards

* [json-schema](http://json-schema.org/)
* [GraphQL](http://graphql.org/)
* [UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language)
* [YANG](https://tools.ietf.org/html/rfc7950)
* [ASN.1](http://www.itu.int/en/ITU-T/asn1/Pages/introduction.aspx) (see [good summary](https://github.com/JonathanWilbur/asn1-d/blob/master/documentation/asn1.md#in-summary) about this protocol)
* [CSDL](http://www.odata.org/documentation/odata-version-3-0/common-schema-definition-language-csdl/)
