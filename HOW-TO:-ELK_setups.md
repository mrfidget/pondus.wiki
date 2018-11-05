You need to have node installed in order to run the scripts in the ELK_setups folder. The config file allows adding the ELK host address as an environment variable passed to node at runtime

A typical run would:

`>>ELASTIC_HOST=my.elastic.host node .\index_delete.js`
`STATUS: 200`
`HEADERS: {"access-control-allow-credentials":"true","content-type":"application/json; charset=UTF-8","content-length":"21"}`
`BODY: {"acknowledged":true}`
