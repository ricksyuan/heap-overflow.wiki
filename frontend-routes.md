## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `Header`
    + `NavBar`
    + `Content`
    + `SideBar`
    + `Footer`

The following routes, defined in `App`, will render components in `Content`.

### Questions
+ `/` top questions
+ `/questions` All questions
+ `/questions/tagged/:tagname` Questions with a specific tag
+ `/questions/ask` Ask (create) a question
+ `/questions/:id/title` Show question
+ `/questions/:id/edit` Edit a question

### Answers
+ `/post/:id` (edit answer)

### User
+ `/users` (user index) Allow user search, filtered by tab
+ `/users/login` (new session) User login
+ `/users/signup` (new user) User signup
+ `/users/:id/username` (show user) Display profile

### Tags
+ `/tags` List tags
