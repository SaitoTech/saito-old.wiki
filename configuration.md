Standard configuration file format.

```
{
    {
    "server":
        {
        "host":"this.host",
        "port":12101,
        "publickey":""},
        {
        "endpoint":
            {
            "host":"proxy.or.loadbalancer",
            "port":12101,
            "protocol":"https"},
    "peers":[
        {
        "host":"three.local",
        "port":12103,
        "publickey":"",
        "speed":1000
        }
    ]
}

```