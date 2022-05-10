# Routes 
Travel Bucket uses the following api routes,
each route should be proceeded with '/api'

## User
* /users/ | post | creates a new user
* /users/:id | get | returns User with that id


## Auth
* /auth/ | get | Authenticates a User
* /auth/login | post | Logs in a User
* /auth/logout | get | Logs out a User
* /auth/signup | post | Creates a new user and logs them in
* /auth/unauthorized | get | Returns unauthorized JSON when flask-login authentication fails


## Session
* /session/ | post | logins with credentials and password
* /session/ | delete | logs out the user
* /session/ | get | restores session user


## Heros
* `* /heros/all`
'GET' gets all Heros. Site Admin only
`* /heros/`
'GET' gets all a user's Heros
`* /heros/:id`
'GET' gets a user's Hero by ID
`* /heros/`
'POST' creates a new Hero
`* /heros/:id`
'PUT' edits a user's Hero
`* /heros/:id`
'DELETE' Delete a user's Hero

## Abilities
`* /abilities/all`
'GET' gets all Abilities. Site Admin only
`* /abilities/`
'GET' gets all a user's Abilities
`* /abilities/:id`
'GET' gets a user's Ability by ID
`* /abilities/`
'POST' creates a new Ability
`* /abilities/:id`
'PUT' edits a user's Ability
`* /abilities/:id`
'DELETE' Delete a user's Ability

