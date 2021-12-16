# Organization for Frontend Components:
- `Root`
  - `<App />`
    - `<Splash />`
      - `<NavBar />`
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
### Main Videos Index Page:
- `<NavBar />`
  - `<NavBarLinks />`
  - `/home`
  - `/search`
  - `/watchlist`
  - `/movies`
  - `/series`
  - `<Account />`
    - `/profiles`
    - `/personal links`
    - `/logout`
  - `<Carousel />`
  - `<Genres />`
    -`<Genre />`
      -`<Videos />`
        -`<Video />`
  - `<Footer />`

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
- `<VideoDescription />`
- `<Footer />`

### Search:
- `/search`
- `< NavBar />`
- `<Search />`
- `<Videos />`

### WatchList:
- `/watchlist`
- `< NavBar />`
- `<WatchList />`
- `<Footer />`

### Movies:
- `/movies`
- `< NavBar />`
- `<Movies />`
- `<Footer />`

### Series:
- `/movies`
- `< NavBar />`
- `<Series />`
- `<Footer />`
