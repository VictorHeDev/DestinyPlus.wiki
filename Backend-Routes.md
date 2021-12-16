# HTML

+ GET / StaticPagesController#root - Initial Splash Page

# API Endpoints
users
+ POST /api/users - sign up the user
+ GET /api/user - gets the user when logged in

session
+ CREATE /api/sessionForm - Signup user
+ POST /api/sessionForm - Login user
+ DELETE /api/session - Logout user

profiles
+ GET /api/profiles - gets all the profiles of the user when logged in
+ POST /api/profile - create a new profile 

+ GET /api/profiles/:id - retrieves information for one specific profile 
+ PATCH /api/profiles/:profileId - edit nickname and avatar picture
+ PUT /api/profiles/:profileId - edit nickname and avatar picture
+ DELETE /api/profiles/:profileId - destroy profile

genres
+ GET /api/genres - retrieves all of the possible genres
+ GET /api/genres/:id - retrieves one specific genre

videos
+ GET /api/videos - Video Homepage: has a carrousel and a collection of videos organized by genre. Retrieves all videos 
+ GET /api/videos/:videoId - Video Details/Description Page
+ GET /api/videos/:videoId/watch - Video Player

watchlists
+ GET /api/watchlist/ - Entire personal list of videos
+ POST /api/watchlist/ - Adds video to user profile's watchlist 
+ GET /api/watchlist/:id - Shows one particular watchlist item
+ DELETE /api/watchlist/:id - Remove video/watchlist item from user profile's watchlist