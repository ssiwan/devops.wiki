GET _search
{
  "query": {
    "match_all": {}
  }
}

GET _cat/indices/filebeat-*

DELETE filebeat-2005.02.15

GET /filebeat-*/_search
{
  "query": {
    "match_all": {}
  }
}
GET /filebeat-2017.02.23/_search
{
  "query": {
    "match_all": {}
  }
}

GET /filebeat-2017.02.23/_search
{
    "query": {
        "range" : {
            "@timestamp" : {
                "gte" : "now-1d/d"
            }
        }
    }
}


GET /filebeat-*/_search
{
    "query": {
        "range" : {
            "@timestamp" : {
                "gte" : "now-1d/d"
            }
        }
    }
}