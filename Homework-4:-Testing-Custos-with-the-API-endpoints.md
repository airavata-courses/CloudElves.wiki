--> After successful Custos deployment,

--> Creating a Jmeter script

- For that we need : 
1) Base URL : https://js-157-36.jetstream-cloud.org:32036/
2) API endpoints : 
Registering User : 
API - /user-management/v1.0.0/user 
Request type : POST
Header : {Authorization : Bearer API key}
Params 👍 ` {`
`"username":"UserA",`
`"first_name":"Jhon",`
`"last_name":"Creg",`
`"email":"jhon@gmail.com",`
`"password":"12345",`

`"temporary_password":false`
`}`
