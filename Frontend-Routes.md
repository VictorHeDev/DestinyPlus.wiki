# Organization for Frontend Components:
- Root
  - App
    - NavSideBar
      - NavLinks
    - [ Main Component ]
    - Footer

If not logged in:
- / (exact) 
  - /login
    - SessionForm
  - /signup
    - SessionForm
  - SplashContent
  - Footer
    - Redirect to Personal Website, LinkedIn, GitHub links

If logged in:
- /home or /browse
  - /search
  - MediaIndex
    - /watchlist
      - User -> Profile's watchlist
    - Video Genres/Categories
      - /browse/videoId
        - Video


Modals:
- Signup
- Login
- ProfileDetails
