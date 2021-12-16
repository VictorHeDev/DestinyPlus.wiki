```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: victorhedev@gmail.com,
      },

      profiles: {
          1: {
            id: 1,
            avatar: "https://github.com/VictorHeDev/DestinyPlus/blob/main/app/assets/images/avatars/profile_1.jpeg?raw=true"
            name: "vic"
            watchVideoIds: [1, 2, 3]
          },
          2: {
            id: 2,
            avatar: "https://github.com/VictorHeDev/DestinyPlus/blob/main/app/assets/images/avatars/profile_1.jpeg?raw=true"
            name: "hank"
            watchVideoIds: [4, 5, 6]
          },
          3: {
            id: 3,
            avatar: "https://github.com/VictorHeDev/DestinyPlus/blob/main/app/assets/images/avatars/profile_1.jpeg?raw=true"
            name: "emmay"
            watchVideoIds: [7, 8, 9]
          },
      },

      genres: {
        1: {
          id: 1,
          name: "Comedy",
          videoIds: [1, 3, 5, 14]
        },
        2: {
          id: 2,
          name: "Action",
          videoIds: [3, 12, 16]
        },
      },
      
      videos: {
        1: {
          id: 1,
          title: "american dragon jake long",
          description: "Jake Long is a skateboarding teenager who secretly is a fire-breathing dragon and the magical protector from New York City. He uses his duties as a dragon to help defend the underground magical world of New York City, while continuing his training."
          year: "2005",
          runtime: "2 seasons",
          mediatype: "tv",
          thumbnailUrl: "/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBCZz09IiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--3d6f0a539422a52484d9ed6d504ff708bb3fd89b/american-dragon.jpeg"
        },
        2: {
          id: 2,
          title: "cosmos",
          description: "Following the wildly successful Cosmos: A Spacetime Odyssey, Neil deGrasse Tyson returns as host to translate more revelations of science into a lavish transporting experience, taking audiences on a series of spiritual voyages of exploration. The show reveals previously uncharted realms, including lost worlds, worlds yet to come, and the worlds that humans may one day inhabit."
          year: "2020",
          runtime: "1 season",
          mediatype: "tv"
          thumbnailUrl: "/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBDUT09IiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--6d6d1ee6919f4da6e7726bd526767793bbd766b1/cosmos.jpeg"
        },
        3: {
          id: 3,
          title: "avengers",
          description: "Loki, the adopted brother of Thor, teams-up with the Chitauri Army and uses the Tesseract's power to travel from Asgard to Midgard to plot the invasion of Earth and become a king. The director of the agency S.H.I.E.L.D., Nick Fury, sets in motion project Avengers, joining Tony Stark a.k.a. the Iron Man; Steve Rogers, a.k.a. Captain America; Bruce Banner, a.k.a. The Hulk; Thor; Natasha Romanoff, a.k.a. Black Widow; and Clint Barton, a.k.a. Hawkeye, to save the world from the powerful Loki and the alien invasion."
          year: "2012",
          runtime: "143 minutes",
          mediatype: "movie"
          thumbnailUrl: "/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBEQT09IiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--8771b0b76aeabd4d14f9e3766732292e885c3fce/avengers.jpeg"
        },
      },
   
    
      watchlists: {
        1: {
          id: 1,
          profileId: 1,
          videoId: 1
        },
        2: {
          id: 2,
          profileId: 1,
          videoId: 2
        },
        3: {
          id: 3,
          profileId: 1,
          videoId: 3
        },
        4: {
          id: 4,
          profileId: 1,
          videoId: 4
        },
      },

      ui: {
        loading: false,
        color: 3-4 color compliments -> create an array and 
        theme: 
        modal: "signup"
      },
   
      session: {
        currentProfile: {
          id: 3,
          name: 'Jon!',
          avatar: "https://github.com/VictorHeDev/DestinyPlus/blob/main/app/assets/images/avatars/profile_1.jpeg?raw=true"
        }
      },

      errors: {
        session: {
          login: ["Please enter a valid email.",
          password: ["Your password must contain at least 6 characters."]
        },     
      },
    },
  },
}
