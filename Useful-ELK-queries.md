## Delete by id
`DELETE /pondus/weights/**[THE RECORD ID]** HTTP/1.1`
`Host: **[THE HOST]**`
`cache-control: no-cache`
`Postman-Token: ac56713d-ab64-4099-a202-0dda491ab850`

***

## Update by id
`POST /pondus/weights/**[THE RECORD ID]**/_update HTTP/1.1`
`Host: **[THE HOST]**`
`Content-Type: application/json`
`cache-control: no-cache`
`Postman-Token: 923c1156-d9c3-4b8e-a2e4-294bfe49f37d`
`{`
    `"doc" : {`
        `"kilogram" : "20.00"`
    `}`
`}------WebKitFormBoundary7MA4YWxkTrZu0gW--`