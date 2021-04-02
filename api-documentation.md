# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Users

* Sign Up

  * `POST /users/sign-up`

* Log In

  * `POST /users/log-in`

## Tasks

  * `GET /tasks`              - Gets all the tasks from the current list selection
  * `GET /tasks/:taskId`      - Gets a specific task from a list
  * `POST /tasks`             - Posts a new task to a specific list
  * `PUT /tasks/:taskId`      - Update a specific task from a list
  * `DELETE /tasks/:taskId`   - Deletes a task from a list

## Lists

  * `GET /lists`              - Gets all lists
  * `GET /list/:listId`       - Gets a specific list
  * `POST /lists`             - Posts a new list
  * `PUT /lists/:listId`      - Updates a specific list
  * `DELETE /lists/:listId`   - Deletes a list