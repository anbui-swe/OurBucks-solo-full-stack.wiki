![db schema ](https://i.ibb.co/M8T1Gh1/Screen-Shot-2022-10-25-at-9-19-41-AM.png)


## Backend Routes 
### Users
- GET /api/users/
Returns the information for all users

- GET /api/users/:id
Returns the information for one user

### Sessions
- GET /api/auth/
Returns the information for the logged in user

- POST /api/auth/signup
Signs a new user up

- POST /api/auth/login
Logs in a user

- DELETE /api/auth/
Logs out a user