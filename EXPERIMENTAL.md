<img src="https://camo.githubusercontent.com/44ce03256400f1c096ab8e96a22e43508001939b/687474703a2f2f692e696d6775722e636f6d2f7334544b7062462e706e67" width=300>

## SENTINL _Experiments_
This section documents new and experimental features until included in the official documentation.

##### Get Started
* Install the latest [release](https://github.com/sirensolutions/sentinl/releases/tag/tag-6.2.4)
* Feedback is incredibly useful to maximize the potential of these features. Please be generous!
* New features cannot be backported to 5.x at this time, sorry!


------------

### Experiments

* [Wizard Editor](#sentinl-wizard)
* [Timelion Watchers](#timelion-watchers)
* [Kable Watchers](#kable-watchers)
* [SQL Translator](#sql-translator)
* [Error Messages](#error-messages)

------------

### SENTINL WIZARD
The latest builds of SENTINL provide users with a Wizard to easily generate Alerts from timeseries. For advanced users, business as usual!

Initialize the New Wizard to begin the process from the `new` menu:

![image](https://user-images.githubusercontent.com/1423657/44280910-6e869100-a256-11e8-8c45-c56e53e8feba.png)

##### Watcher Details
Let's begin with the basic Watcher details:

* choose a unique name for your watcher
* select the target index _(auto-complete friendly!)_
* select the frequency of execution

![image](https://user-images.githubusercontent.com/1423657/44281176-3469bf00-a257-11e8-9203-4326fe72a38f.png)

##### Match Condition
Next we'll start forming our Match Condition to determine when the Watcher should take action:

![image](https://user-images.githubusercontent.com/1423657/44281270-83175900-a257-11e8-801c-2999f1c29c4b.png)

As you select data and conditions, the preview chart will be populated to suggest potential matches:

![image](https://user-images.githubusercontent.com/1423657/44281332-be198c80-a257-11e8-87bf-b1f86d49b983.png)

##### Actions
Once you're happy with your matching rules, select any Action to be executed upon results:

![image](https://user-images.githubusercontent.com/1423657/44281386-e608f000-a257-11e8-9c39-1b7895a69700.png)

###### Action Templates
The latest releases offer an _instant-template_ validation feature, allowing you to form `mustache` template against the results currently available to the wizard.

![image](https://user-images.githubusercontent.com/1423657/44283400-9974e300-a25e-11e8-8ed9-8c3272cb6739.png)

###### ... to be continued


----------

### TIMELION WATCHERS
Did you know you could use SENTINL to execute *Timelion* _(and Kable)_ queries to generate Alerts? 

That's right! All of Timelion's math and aggregation functions are now at your fingertips, with just a few adjustments to handle the format until completely matured, and allowing external datasources such as [InfluxDB](https://github.com/lmangani/timelion-influxdb) and [Prometheus](https://github.com/lmangani/timelion-prometheus) natively.

#### Timelion API: Inside the beast
Timelion speaks `seriesList` internally, mostly used to render its results. We'll use the same series to trigger our alerts and isolate our results. To get a sense of what the Timelion API returns, check this `curl` example:

```
curl -XPOST \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/plain, */*" \
-H "kbn-xsrf: anything" -H "Connection: keep-alive" \
localhost:5601/api/timelion/run \
-d '{"sheet":[".es(*).label(all)"],"time":{"from":"now-15m","interval":"auto","mode":"quick","timezone":"Europe/Berlin","to":"now"}}'
```

This is the bare data structure our Timelion Watchers will receive back:
```json
{
        "type": "seriesList",
        "list": [
          {
            "data": [ [timestamp, value] ],
            "type": "series",
            "fit": "nearest",
            "label": "spike",
            
          }
        ]
      }
```

#### Example Watcher
Here's a reasonably simplex Timelion Watcher for SENTINL to use as reference.

From the Top down:
* Trigger: run this watcher every 5 minutes
* Input: execute a timelion expression, filtering out values < 100
* Condition: check if timelion returned any timeseries
* Transform: compress the timeseries and keep non-null values only + a counter
* Action: send an email out using `mustache` against the generated payload
```json
{
  "trigger": {
    "schedule": {
      "later": "every 5 minutes"
    }
  },
  "input": {
    "search": {
      "timelion": {
        "sheet": [
          ".es(index=hep-*, timefield=@timestamp,q='measurement_name:something', metric=avg:something.counter).derivative().if(lt,100,null).label(spike)"
        ],
        "time": {
          "from": "now-5m",
          "interval": "auto",
          "mode": "quick",
          "timezone": "Europe/Berlin",
          "to": "now"
        }
      }
    }
  },
  "condition": {
    "script": {
      "comment": "check if any results were returned by our expression",
      "script": "payload.sheet[0].list[0].data.length >= 0"
    }
  },
  "transform": {
    "script": {
      "comment": "reduce results and omit nulls",
      "script": "payload.sheet[0].list[0].data = payload.sheet[0].list[0].data.filter(function(point) { return point[1] != null; }); payload.stats.resCount = payload.sheet[0].list[0].data.length"
    }
  },
  "actions": {
    "email_alarm_6fdebd1b-2afe-4e87-971c-a3fe2df3e77a": {
      "name": "email alarm",
      "throttle_period": "1s",
      "email": {
        "to": "",
        "from": "",
        "stateless": false,
        "subject": "timelion results",
        "priority": "high",
        "body": "number of results: {{payload.stats.resCount}}"
      }
    }
  },
  "disable": true,
  "report": false,
  "title": "watcher_timelion",
  "save_payload": true,
  "spy": false,
  "impersonate": false
}
```

Our Timelion watcher should be generated and ready for execution:
![image](https://user-images.githubusercontent.com/1423657/44280601-8873a400-a255-11e8-8bae-2aa7d4e59fed.png)

Next: bring your own Timelion expressions and test some fancy scenarios!



###### ... to be continued


----------

### KABLE WATCHERS
Kable is a close cousin of Timelion and precursor of Canvas, offering an interesting and powerful Document-oriented query language. The `Kable` project has been revived with the latest features for your enjoyment: https://github.com/lmangani/kibana-kable

#### Example Watcher
Kable's watcher can be tunneled through `Timelion` expressions using the custom function `.kable()`

#### Curl Example
To get a sense of what the Kable API returns, check this `curl` example:
```
curl -XPOST \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/plain, */*" \
-H "kbn-xsrf: anything" -H "Connection: keep-alive" \
localhost:5601/api/timelion/run \
-d '{"sheet":[".kable(expression='.index(_all).timeseries(field=@timestamp,interval=5m)')"],"time":{"from":"now-15m","interval":"auto","mode":"quick","timezone":"Europe/Berlin","to":"now"}}'
```


###### ... to be continued

----------

### SQL Translator
Sentinl 6.2+ ships with a _very basic_ SQL query translator to Elastic DSL queries, with the following endpoints:

* /api/sentinl/sql/translate
* /api/sentinl/sql/execute/{index}

Here's a simple example:

##### SQL Query
```SELECT id,name FROM shop WHERE shop_id BETWEEN 5 AND 10```

##### SQL Translate Query
```
curl -XPOST \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/plain, */*" \
-H "kbn-xsrf: anything" -H "Connection: keep-alive" \
localhost:5601/api/sentinl/sql/translate \
-d '{"sql_query": "SELECT id,name FROM shop WHERE shop_id BETWEEN 5 AND 10"}'
```
##### Response
```json
{
  "dsl_query": {
    "query": {
      "bool": {
        "must": [],
        "must_not": [],
        "filter": [
          {
            "range": {
              "shop_id": {
                "gte": {
                  "type": "number",
                  "value": "5"
                },
                "lte": {
                  "type": "number",
                  "value": "10"
                }
              }
            }
          }
        ]
      }
    },
    "aggregations": {
      "id": {
        "terms": {
          "field": "id"
        },
        "aggregations": {
          "name": {
            "terms": {
              "field": "name"
            }
          }
        }
      }
    }
  }
}
```

###### ... to be continued

----------

### ERROR MESSAGES

Forgot to configure your Action integration or made a script error? 
No problem! SENTINL will still run your Watcher and notify about any errors:

![image](https://user-images.githubusercontent.com/1423657/44297580-358d0180-a2d4-11e8-86c6-e5aea7a7cfb6.png)