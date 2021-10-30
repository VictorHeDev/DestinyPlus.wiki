# Organization for Frontend Components:
- Root
  - <App />
    - <NavSideBar />
      - <NavLinks />
    - [ Main Component ]
    - <Footer />

If not logged in:
- / (exact) 
  - <SplashNavBar />
    - /login
      - <SessionForm />
    - /signup
      - <SessionForm />
  - SplashContent
    - <BundleInfo />
      - <Affiliates />
    - <FavoriteStories />
    - <WatchTheWayYouWant />
    - <Originals />
    - <DevicesSupported />
    - <FAQ />
  - Footer
    - Redirect to Personal Website, LinkedIn, GitHub links

If logged in:
- <NavBar />
  - /logout
  - /search
  - /watchlist
- /home or /browse
  - <Carousel />
  
  - /videosIndex
    - /watchlist ?
      - User -> Profile's watchlist
    <Category />
    - Video Genres/Categories
      - /browse/videoId
        - videoIndexItem
  - <Footer />
    - Redirect to personal links

Modals:
- Signup
- Login
- ProfileDetails
