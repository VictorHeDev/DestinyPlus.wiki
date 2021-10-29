# HTML

+ GET / StaticPagesController#root - Initial Page

# API Endpoints
users
+ GET /api/user - gets profiles of the user when logged in
+ POST /api/users - sign up the user

session
+ POST /api/session - Login user
+ DELETE /api/session - Logout user

videos
+ GET /api/browse - Homepage
+ GET /api/browse/:id - Video Details Page
+ GET /api/browse/:id/watch - Video Player

genres - For search bar ...
+ GET /api/genres

watchlists
+ GET /api/watchlist/:user_id ... profile_id? - Personal list of videos
+ POST /api/watchlist/:user_id - Adds video to user's watchlist 

search
+ GET /api/search - searches the videos based on name (or genre)