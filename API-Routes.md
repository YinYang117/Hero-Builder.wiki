Splash
This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.

GET /
Auth/Users
Users can sign up, log in, or log in as demo user.

GET /signup
POST /signup
GET /login
POST /login
Projects
GET /projects : get a list of all projects you are on
GET /projects/:projectId: get details about a specific project
POST /projects: add a new project
PUT /projects/:projectId: edit details of a project
DELETE /projects/:projectId: delete a project, including all associated records
To-do Lists
GET /lists: of all lists you are on (BONUS?)
GET /lists/:listId: get details about a specific list
POST /lists: add a new list
PUT /lists/:listId: edit details of a list
DELETE /lists/:listId: delete a list, including all associated records
Tasks
GET /tasks : get a task of all tasks you are on (BONUS?)
GET /tasks/:taskId: get details about a specific task
POST /tasks: add a new task
PUT /tasks/:taskId: edit details of a task
DELETE /tasks/:taskId: delete a task
Messages
GET /messages: get all messages for a project
POST /messages: add a new message
PUT /messages/:messageId: edit details of a message
DELETE /messages/:messageId: delete a message
Comments
GET /comments/:commentId: get details about a specific comment
POST /comments: add a new comment
PUT /comments/:commentId: edit details of a comment
DELETE /comments/:commentId: delete a comment
Assignments
GET /assignments: get all assignments for a specific user
GET /assignments/:assignmentId: get details about a specific assignment
POST /assignments: add a new assignment
PUT /assignments/:assignmentId: edit details of an assignment
DELETE /assignments/:assignmentId: delete an assignment
Project Memberships
GET /memberships: get all memberships for a specific user
GET /memberships/:membershipId: get details about a specific membership
POST /memberships: add a new membership
PUT /memberships/:membershipId: edit details of an membership
DELETE /memberships/:membershipId: delete an membership