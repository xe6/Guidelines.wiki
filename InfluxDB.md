# InfluxDB

### Init setup
1. Pull official image
```bash
$ docker pull quay.io/influxdb/influxdb:2.0.0-alpha
```
2. Run the DB in a single container w/o any orchestration
```bash
$ docker run -p 9999:9999 quay.io/influxdb/influxdb:2.0.0-alpha --reporting-disabled
```
3. Enter the UI on 127.0.0.1:9999 & configure DB


### Useful resources
- Node.JS SDK => https://github.com/influxdata/influxdb-client-js
- Flux Query Language Documentation => https://docs.influxdata.com/flux/v0.36/language/
- v2.0 Full Documentatioon => https://v2.docs.influxdata.com/v2.0/
- v2.0 API Documentation => https://v2.docs.influxdata.com/v2.0/api/