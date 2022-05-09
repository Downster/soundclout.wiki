### Users Routes

- POST /users - signup a new user

### Session Routes

- GET /session - get safe info of logged in user
- POST /session - login and get JWT
- DELETE /session - delete JWT and logout

### Song Routes

- GET /songs - get all songs
- DELETE /songs/:songId delete song by id
- PATCH /songs/:songId update/edit song by id
- POST /songs/ create new song

### Search Route

- GET /search - get all songs and users to be filtered by logic in the frontend


### Likes Routes

- GET /likes - get all likes
- DELETE /likes/:likeId - delete a like
- POST /likes - create a new like
- GET /likes/:userId - get a likes by user Id


### Genres Routes

- GET /genres - get all genres

### Comments Routes

- GET /comments/:songId - get all comments for a specific song
- POST /comments - post a new comment
- PATCH /comments/:commentId - edit a comment
- DELETE /comments/:commentId - delete a comment
