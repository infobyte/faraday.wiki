# Search

### Using Search Field in Faraday V 4

In ordear to ease the need of searching we've developed a way to use the search bar in order to be able to select the search fields and easily build the queries needed.

To select Vulns click on **Vulnerability** as the image bellow:

![](images/filters/filters_0.png)

then select the desired **Field** as:

![](images/filters/filters_01.png)

Operator value **Contains**:

![](images/filters/filters_02.png)

and then type the value that will be searched:

![](images/filters/filters_03.png)


After finishing typing hit Enter or click on the search button


# Filters 

### Making search queries

Clients can make advanced searchs using the UI Clicking on the **Switch to advanced mode** Link, after doing this the search field will admit using a dictionary with values as the description bellow

`{"name": <fieldname>, "op": <operatorname>, "val": <argument>}`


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
so to do this query it can be used something like this:

![](images/filters/filters_03.png)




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

