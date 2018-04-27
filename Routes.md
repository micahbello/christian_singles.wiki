### HTML

`GET / StaticPagesController#root`

### API Endpoints

#### Users




Frontend Routes

*login/
*signup/
*browse/new (browse through new potential matches)
*browse/online (browse through online potential matches)
*browse/distance (browse through potential matches listed by distance desc)
*browse/score (browse through potential matches listed by match score desc)
*messages/ (view current user's chat history)
*discovery-preferences/ (edit and update search preferences)

API Endpoints

1. Users controller
* POST/api/users/new - sign up
* POST/api/session/new - log in
* GET/api/users - Browse users who match current user's preferences
* GET/api/user/:id - individual user profile lookup

2.messages 
* POST /api/users/:id/messages/new - message individual users
* GET /api/users/:id/messages - view a current users chat history


