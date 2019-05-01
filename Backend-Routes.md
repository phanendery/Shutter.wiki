# HTML

* `GET / StaticPagesController#root`

# API Endpoints

# users
 
* `GET /api/users - user sign up page`
* `POST /api/users - user can sign up`

# session

* `POST /api/session - user log in`
* `DELETE /api/session - user log out`

# pictures

* `GET /api/pictures` - returns relevant picture (filtered by data/params)
* `GET /api/pictures/:id` - returns picture with the matching id
* `POST /api/pictures` - user uploads a picture 
* `DELETE /api/pictures/:id` - users remove a picture with the matching id

# follows

* `POST /api/chirps/:pic_id/follow` - follow a user
* `DELETE /api/chirps/:pic_id/follows` - unfollow a user

