# Filters 

### Making search queries

Clients can make GET requests on individual instances of a model (for example, GET /api/person/1) and on collections of all instances of a model (GET /api/person). To get all instances of a model that meet some criteria, clients can make GET requests with a query parameter specifying a search. The search functionality in Flask-Restless is relatively simple, but should suffice for many cases.

Quick examples
The following are some quick examples of creating search queries with different types of clients. Find more complete documentation in subsequent sections. In these examples, each client will search for instances of the model Person whose names contain the letter “y”.

Using the Python requests library:

##### filters

A list of objects of one of the following forms:

`{"name": <fieldname>, "op": <operatorname>, "val": <argument>}`

or:

`{"name": <fieldname>, "op": <operatorname>, "field": <fieldname>}`

In the first form, `<operatorname>` is one of the strings described in the Operators section, the first `<fieldname>` is the name of the field of the model to which to apply the operator,`<argument>`is a value to be used as the second argument to the given operator. In the second form, the second `<fieldname>` is the field of the model that should be used as the second argument to the operator.

`<fieldname>` may alternately specify a field on a related model, if it is a string of the form `<relationname>__< fieldname>`.

If the field name is the name of a relation and the operator is `has` or `any`, the `val` argument can be a dictionary with the arguments representing another filter to be applied as the argument for `has` or `any`.

The returned list of matching instances will include only those instances that satisfy all of the given filters.

Filter objects can also be arbitrary Boolean formulas. For example:

```
{"or": [<filterobject>, {"and": [<filterobject>, ...]}, ...]}
```
`limit`

A positive integer which specifies the maximum number of objects to return.

`offset`

A positive integer which specifies the offset into the result set of the returned list of instances.

`order_by`

A list of objects of the form:

```
{"field": <fieldname>, "direction": <directionname>}
```
where `<fieldname>` is a string corresponding to the name of a field of the requested model and `<directionname>` is 
either `asc` for ascending order or `desc` for descending order.

`<fieldname>` may alternately specify a field on a related model, 
if it is a string of the form `<relationname>__<fieldname>`.

`group_by`

A list of objects of the form:

`{"field": <fieldname>}`

where `<fieldname>` is a string corresponding to the name of a field of the requested model.

`<fieldname>` may alternately specify a field on a related model, if it is a string of the form `<relationname>__<fieldname>`.


`single`

A Boolean representing whether a single result is expected as a result of the search. If this is true and either no results or multiple results meet the criteria of the search, the server responds with an error message.
If a filter is poorly formatted (for example, op is set to '==' but val is not set), the server responds with 400 Bad Request.

Changed in version 0.17.0: Removed the disjunction mapping in favor of a more robust Boolean expression system.

`Operators`

The operator strings recognized by the API incude:

```
==, eq, equals, equals_to
!=, neq, does_not_equal, not_equal_to
>, gt, <, lt
>=, ge, gte, geq, <=, le, lte, leq
in, not_in
is_null, is_not_null
like
ilike
has
any
```

#### Manage vulns (aka status report) fields

|Field name | Field Type | Valid Operators | Confirmed Working                               |
| ----- | ------ | ---------- | ------- |
|name   | `string` | `all` |                                                                 |
|description  | `string` | `all`|                                                           |
|severity | `severities enum` | `eq`, `neq` |                                                |
|target | `string` | `all`|                                                                  |
|service | `relationship` |  |                                                               |
|service.name |  `string` | `all`|                                                           |
|service.port | `number` | `eq`, `neq`, `>`,` >=`, `<`, `<=`|                                |
|easeofresolution (ease_of_resolution in model) |  `ease_of_resolutions enum` | `eq`, `neq`| |
|references (reference_instances in model) | `relationship` | |                              |
|references.name | `string` | `all` |                                                        |
|resolution | `string` | `all`|                                                              |
|data | `string` | `all`|                                                                    |
|request | `string` | `all`|                                                                 |
|method | `string` | `all`|                                                                  |
|response | `string` | `all` |                                                               |
|pname (parameter_name en el modelo) | `string` | `all`|                                     |
|params (parameters en el model) | `string` | `all`|                                         |
|path| string | `all` |                                                                      |
|query (query_string en el modelo) | `string` | `all`|                                       |
|website | `string` | `all` |                                                                |
|creator | `relationship` | |                                                                |
|creator.username | `string` | `all`|                                                                |
|type  | `vuln_types enum` | `eq`, `neq`|                                                    |
|confirmed | `boolean` | `eq`, `neq` |                                                       |
|id | `number` | `eq`, `neq`, `>`, `>=`, `<`, `<=`|                                          |

Data types

    boolean = [ true, True, false, False ]

    EASE_OF_RESOLUTIONS = [
        'trivial',
        'simple',
        'moderate',
        'difficult',
        'infeasible'
    ]
    
    VULN_TYPES = [
        'vulnerability',
        'vulnerability_web',
        'vulnerability_code'
    ]
    
    SEVERITIES = [
        'critical',
        'high',
        'medium',
        'low',
        'informational',
        'unclassified',
    ]

    STATUS = [
        'open',
        'closed',
        'filtered'
    ]

    

##### Some examples 

Endpoint

`http://localhost:5985/_api/v2/ws/testws1/vulns/filter?q={"filters": [...]}`

Basic one

`name == "test 1"`
```json
{
    "filters": [
                { "name": "name", 
                    "op": "eq",  
                   "val": "test1" 
                }
               ]
}
```
With `and`

`severity == medium`

```json
{
    "filters": [
                { "name": "name", 
                    "op": "eq",  
                   "val": "test1" 
                },
                { "name": "severity",  
                    "op": "eq",
                   "val": "medium" 
                } 
              ]
}
```

A bit complex one

`name like "t%" and (severity == "critical" or severity == "medium")`

```json
{ "filters": [ 
                { "name": "name", "op": "like", "val": "t%"  }, 
                {  "or": [ 
                     { "name": "severity",    "op": "eq",    "val": "medium"  } ,
                     { "name": "severity",    "op": "eq",    "val": "critical"  }
                  ] 
                 } 
            ]
}
```


With case insensitive logic and fields with relationships

`name ilike "%php%" and (service.name like "%http%" or service.port eq 80)`

```json
{ "filters": [ 
                { "name": "name", "op": "ilike", "val": "%php%"  }, 
                {  "or": [ 
                     { "name": "service", 
                        "op": "has",  
                        "val": { "name": "name", "op": "like",  "val": "%http%" } 
                      } ,
                     { "name": "service", 
                        "op": "has",  
                       "val": { "name": "port", "op": "eq",  "val": "80" } 
                     }
                   ] 
                } 
            ]
}
```

Previous filters but just the ones created by user `faraday`

`name ilike "php%" and (service.name like "%http%" or service.port eq 80) and creator.username == 'faraday'`

```json
{ "filters": [
                { "name": "creator", 
                    "op": "has",
                   "val": { "name": "username", "op": "eq",  "val": "faraday" } } ,
                { "name": "name", "op": "ilike", "val": "%php%"  }, 
                {  "or": [ 
                     { "name": "service", 
                        "op": "has",  
                        "val": { "name": "name", "op": "like",  "val": "%http%" } 
                      } ,
                     { "name": "service", 
                        "op": "has",  
                       "val": { "name": "port", "op": "eq",  "val": "80" } 
                     }
                   ] 
                } 
            ]
}
```

### HOSTS

#### Manage hosts fields

Endpoint

`http://localhost:5985/_api/v2/ws/testws1/hosts/filter?q={"filters": [..]`

|Field name | Field Type | Valid Operators |
| ----- | ------ | ---------- |
|ip   | `string` | `all` |
|hostnames   | `relationship` | |
|hostnames.name   | `string` | `all` |
|services | `relationship` |  |
|services.name |  `string` | `all`|
|services.port | `number` | `eq`, `neq`, `>`,` >=`, `<`, `<=`|
|services.status | `status enum` | `eq`, `neq` |
|os   | `string` | `all` |
|owned |  `boolean` | `eq`, `neq` |
|vulnerability_critical_generic_count|`number` |`eq`, `neq`, `>`,` >=`, `<`, `<=` |
|vulnerability_high_generic_count |`number` | `eq`, `neq`, `>`,` >=`, `<`, `<=`|
|vulnerability_medium_generic_count |`number` |`eq`, `neq`, `>`,` >=`, `<`, `<=` |
|vulnerability_low_generic_count | `number`| `eq`, `neq`, `>`,` >=`, `<`, `<=`|
|vulnerability_info_generic_count |`number` | `eq`, `neq`, `>`,` >=`, `<`, `<=`|
|vulnerability_unclassified_generic_count | `number`|`eq`, `neq`, `>`,` >=`, `<`, `<=` |

Some examples

```json
{"filters": [
       { "and":  [
              { "name": "hostnames", 
                  "op": "any", 
                 "val": { "name": "name", 
                            "op": "eq", 
                           "val": "asdf1" 
                        }
              }
          ] 
      } 
  ] 
}
```

```json
{"filters": [
       { "and":  [
              { "name": "services", 
                  "op": "any", 
                 "val": { "name": "port", 
                            "op": "eq", 
                           "val": "80" 
                        }
              }
          ] 
      } 
  ] 
}
```

```json
{
    "filters": [
                { "name": "ip", 
                    "op": "like",  
                   "val": "192.168.0.%" 
                }
               ]
}
```

