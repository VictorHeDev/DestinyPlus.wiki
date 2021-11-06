# Organization for Frontend Components:
- `Root`
  - `<App />`
    - `<Splash />`
      - `<NavSideBar />`
        - `<NavLinks />`
      - `[ Main Component ]`
      - `<Footer />`

## If not logged in:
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
    - `Redirect to Personal Website, LinkedIn, GitHub links`

## If logged in:
### Main video index page:
- `<NavBar />`
  - `/logout`
  - `/search`
  - `/watchlist`

- `<Browse />`
- `/browse`
  - `<FeaturesCarousel />`
  
  - `<GenresIndex />`
    - `<GenreItem />`
      - `<VideosIndex />`
        - `<Video />`
          - `/browse/:videoId`
  - `<Footer />`
    - `Redirect to personal links`

### Video Show page:
- `/browse/:videoId`
- `<NavBar />`
- `<VideoShow />`
- `<Footer />`

### WatchList:
- `/profiles/:profileId/watchlist`
- `< NavBar />`
- `<WatchList />`
- `<Videos />`

### Modals:
- `Signup`
- `Login`
- `ProfileDetails`
