# HTML

+ GET / StaticPagesController#root - Initial Splash Page

# API Endpoints
users
+ GET /api/user - gets profiles of the user when logged in
+ POST /api/users - sign up the user

profiles
+ GET /api/:profileId - gets profiles of the user when logged in
+ PATCH /api/:profileId - edit nickname // bonus functionality for now
+ PATCH /api/:profileId - for watchlist // look into this :dependent destroy watchlist
+ POST /api/profile - create the profile 

session
+ CREATE /api/sessionForm - Signup user
+ POST /api/sessionForm - Login user
+ DELETE /api/session - Logout user

videos
+ GET /api/browse - Video Homepage: has a carrousel and a collection of videos organized by genre
+ GET /api/browse/:videoId - Video Details Page
+ GET /api/browse/:videoId/watch - Video Player

watchlists
+ GET /api/:profileId/watchlist/ - Personal list of videos
+ POST /api/:profileId/watchlist/ - Adds video to user profile's watchlist 
+ PATCH /api/:profileId/watchlist/ - Change videos
+ DELETE /api/:profileId/watchlist/ - Remove video from user profile's watchlist

search
+ GET /api/search - searches the videos based on name (or genre)