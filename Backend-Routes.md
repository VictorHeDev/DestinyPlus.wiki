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
+ DELETE /api/profile - destroy profile

session
+ CREATE /api/sessionForm - Signup user
+ POST /api/sessionForm - Login user
+ DELETE /api/session - Logout user

videos
+ GET /api/videos - Video Homepage: has a carrousel and a collection of videos organized by genre
+ GET /api/videos/:videoId - Video Details Page
+ GET /api/videos/:videoId/watch - Video Player

watchlists
+ GET /api/watchlist/ - Personal list of videos
+ POST /api/watchlist/ - Adds video to user profile's watchlist 
+ PATCH /api/watchlist/ - Change videos
+ DELETE /api/watchlist/ - Remove video from user profile's watchlist

search
+ GET /api/search - searches the videos based on name (or genre)