Welcome to the animerocket wiki!
Descripción
Esta API se genera para el proyecto de estadías de la Universidad UNID. Los endpoints disponibles son:

/users
/leads
/candidates

API candidates
[GET] /candidates

Response 200
`{`
    `"Candidates": [`
        `{`
            `"id": 1,`
            `"name": "ñaul",`
            `"phone": "9221285523",`
            `"email": "prueba@hotmail.com",`
            `"address": "machupichu",`
            `"created_at": "2024-06-23T01:31:22.000000Z",`
            `"updated_at": "2024-06-23T01:31:22.000000Z"`
        `},`
        `{`
            `"id": 2,`
            `"name": "ñaul",`
            `"phone": "9221285523",`
            `"email": "prueba@hotmail.com",`
            `"address": "machupichu",`
            `"created_at": "2024-06-25T00:10:52.000000Z",`
            `"updated_at": "2024-06-25T00:10:52.000000Z"`
        `}`
    `]`
`}`

[POST] /Candidates

Payload:

{
"name":"ñaul",
"phone":"9221285523",
"email":"prueba@hotmail.com",
"address":"machupichu"
}

Response 200
`{`
    `"message": "Candidate created successfully",`
    `"Candidates": {`
        `"name": "raul",`
        `"phone": "9221285523",`
        `"email": "prueba@hotmail.com",`
        `"address": "machupichu",`
        `"updated_at": "2024-06-25T00:17:49.000000Z",`
        `"created_at": "2024-06-25T00:17:49.000000Z",`
        `"id": 3`
    `}`
`}`