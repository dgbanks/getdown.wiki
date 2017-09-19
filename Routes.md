## HTML
* GET / StaticPagesController#root

## API Endpoints
  ### users
  * POST /api/users - sign up
  * GET /api/users - dashboard/profile
  ### sessions
  * POST /api/session - log in
  * DELETE /api/session - log out
  ### groups
  * GET /api/groups/:id - show group
  * POST /api/groups - creates a group
  * PATCH /api/groups/:id - edit a group
  * DELETE /api/groups/:id - delete a group
  ### events
  * GET /api/events/:id - show event
  * POST /api/events - creates an event
  * PATCH /api/events/:id - edit an event
  * DELETE /api/events/:id - delete an event


## Frontend Routes
* /signin
* /signup
* /homepage
* /users/:userId - dashboard/profile
* /groups/new - create a group
* /groups/:groupId - group show
* /groups/:groupId/edit - update a group
* /events/:eventId - event show OR /groups/:groupId/events/:eventId