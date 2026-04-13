With the most up-to-date backend containers running, 

run `npm run dev -- --port 3000`

## Logging in

**Admin:** you need to use postman to register an admin 
***

`POST: http://localhost:8080/api/auth/register`
***

body:
`{
  "email": "{{adminEmail}}",
  "password": "{{password}}",
  "role": "ADMIN"
}`
***


_An admin can add new users with the admin/staff/user role from the admin dashboard_
***


User: you can register an account with the basic role of use via the login page, upon invalid credentials you'll be prompted to create an account



