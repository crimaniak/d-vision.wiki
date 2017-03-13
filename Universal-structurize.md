A lot of formats and protocols provide data in dynamic typed form: json, xml, database recordsets, GraphQL, GET/POST parameters, etc. D is static typed language so we have a fairly frequent problem of putting input data that came in free form into a structure. Sometimes there is provided solution for this (see [mysql-lited](https://github.com/eBookingServices/mysql-lited) `toStruct` template), sometimes no, so user have to make own solution.

Proposed solution: define standard interface to get data from unstructured source and make template to fill provided structure using this interface. Add it to phobos.

Requirements:
* support for all POD types
* support for datetime types
* support for optional values using Nullable! typeclass
* support for nested multilevel structures
* support for name mapping using UDF
* support for value-mapping using UDF


todo: make more readable example
```D
	import vibe.data.json;


	struct Sort
	{
		string predicate;
		bool reverse;
	}

	struct Pagination
	{
		int start;
		int totalItemCount;
		int number;
		int numberOfPages;
	}
	
	struct SearchPredicates
	{
		string s;
	}

	struct TableStatus
	{
		Sort sort;
		SearchPredicates search;
		Pagination pagination;
	}	

	auto src = `{"sort":{"predicate":"email","reverse":false},"search":{},"pagination":{"start":0,"totalItemCount":5,"number":15,"numberOfPages":1}}`;
	auto status = parseJsonString(src);
	
	TableStatus s;
	
	structurize(s, JsonProvider(status));
	
	import std.stdio;
	debug writeln("unserialized from json:", s);

	DictionaryList!(string,true,16L,false) params;
	
	params.addField("s_field","asd");
	params.addField("i_field","123");
	params.addField("d_field","456.78");
	params.addField("b_field","false");
	
	auto p = DictionaryListProvider!(DictionaryList!(string,true,16L,false))(params);
	
	struct Test1
	{
		string s_field;
		int i_field;
		double d_field;
		bool b_field;
	}
	Test1 t;
	
	structurize(t, p);

```