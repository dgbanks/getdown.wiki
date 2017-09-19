## HTML
* GET / StaticPagesController#root

## API Endpoints
  ### users
  * GET /api/users - returns the user information for the User Search feature
  * POST /api/users - sign up
  ### sessions
  * POST /api/session - log in
  * DELETE /api/session - log out
  ### groups

  ### events

## Frontend Routes
* /signin
* /signup
* /homepage
* /users/:userId - dashboard/profile
* /groups/new - create a group
* /groups/:groupId - group show
* /groups/:groupId/edit - update a group
* /events/:eventId - event show OR /groups/:groupId/events/:eventId