# User-facing routes
## `/login`
### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`
## `/signup`
This page displays a signup form.
### Sign up page
* `GET /signup`
* `POST /signup`
## `/`
This page displays the header navigation section with a search bar and login/logout buttons, list section, task section, summary section

### List Section
Displays drop-down selection of all user's lists

* `GET /lists - Gets all lists`

### Task Section
Displays all the tasks of the selected list

* `GET /tasks - Gets tasks`

### Summary Section
Summary displaying complete/incomplete or info about task

* `GET /taskSummary - Gets tasks info`
* `GET /listSummary - Gets lists info`


