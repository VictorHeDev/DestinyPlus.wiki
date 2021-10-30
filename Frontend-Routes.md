# Organization for Frontend Components:
- `Root`
  - `<App />`
    - `<NavSideBar />`
      - `<NavLinks />`
    - `[ Main Component ]`
    - `<Footer />`

If not logged in:
- `/(exact)`
  - `<SplashNavBar />`
    - `/login`
      - `<SessionForm />`
    - `/signup`
      - `<SessionForm />`
  - `<SplashContent />`
    - `<BundleInfo />`
      - `<Affiliates />`
    - `<FavoriteStories />`
    - `<WatchTheWayYouWant />`
    - `<Originals />`
    - `<DevicesSupported />`
    - `<FAQ />`
  - `<Footer />`
    - Redirect to Personal Website, LinkedIn, GitHub links

If logged in:
- `<NavBar />`
  - /logout
  - /search
  - /watchlist
- /home or /browse
  - `<Carousel />`
  
  - /videosIndex ? / genreIndex
    - `<WatchList />`
      - User -> Profile's watchlist
    - Video Genres/Categories
      - `<GenreIndex />` or `<VideoTagIndex />`
      - `<GenreIndexItem />` or `<VideoIndexItem />`
        - /browse/:videoId
  - `<Footer />`
    - Redirect to personal links

Modals:
- Signup
- Login
- ProfileDetails
