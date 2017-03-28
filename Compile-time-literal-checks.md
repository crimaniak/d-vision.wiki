Problem to solve: checking string constants for the required format.

Predefined constants are often used in various formats: sql, json, xml, yaml, etc., etc. It will be good to detect mistakes in it at compile time.
Proposed solution: templates that are named after format checked, must do these checks at compile time. Let's call it _format prefix_. For example:

Examples:
```D
auto conn = new Connection("host="~DB_HOST~";user="~DB_USER~";pwd="~DB_PASS~";db=myappsdb");
scope(exit) conn.close();
conn.query("SELECT * FROM users WHERE email=?", email, ...);
return `{"result:":0, "message":"No errors"}`;
```
Syntax error in query like 'SEELECT ...' will be detected in runtime.

Now with format prefixes:
```D
auto conn = new Connection(connectionString!("host="~DB_HOST~";user="~DB_USER~";pwd="~DB_PASS~";db=myappsdb"));
scope(exit) conn.close();
conn.query(sql!"SELECT * FROM users WHERE email=?", email, ...);
return json!`{"result:":0, "message":"No errors"}`;
```
In last case we have compile-time literal checks and more self-documented code. For example, return value can be declared as string, but with json!() usage at return operator we can see result is json string.

More of this. If we approve a standard interface to be used by tools, we can have partial or full IDE support (checking/coloring/autocomplete) for embedded literals marked by format prefixes, including custom formats.

[Pegged](https://github.com/PhilippeSigaud/Pegged) can be used for this.

Proposed library namespace: std.literal.*

Examples:
```D
import std.literal.json;
import std.literal.diet;
import std.literal.yaml;
```