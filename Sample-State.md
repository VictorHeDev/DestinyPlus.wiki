`
{
  entities: {
    users: {
      1: {
        id: 1,
        email: victorhedev@gmail.com
      },
      2: {
        id: 2,
        email: emmaythebest@gmail.com
      },
      3: {
        id: 1,
        email: mansoobigbrain@gmail.com
      },
      4: {
        id: 1,
        email: stellathegreat@gmail.com
      }
    },
    videos: {
      1: {
        id: 1,
        title: "Lilo and Stitch",
        genre_id: [1, 2],
        description: "A tale of a young girl's close encounter with the galaxy's most wanted extraterrestrial. Lilo is a lonely Hawaiian girl who adopts a small ugly "dog," whom she names Stitch. Stitch would be the perfect pet if he weren't in reality a genetic experiment who has escaped from an alien planet and crash-landed on Earth. Through her love, faith and unwavering belief in ohana, the Hawaiian concept of family, Lilo helps unlock Stitch's heart and gives him the ability to care for someone else."
        year: "2002",
        maturity_rating: "E",
        runtime: "...",
        video_type: "movie"
      },
    }
    genres: { 
      1: {
        id: 1,
        genre: "comedy",
      }
    }
    ui: {
      loading: false,
      modal: "signup"
    },
    session: {
      currentUserId: 1
    }
    errors: {
      login: ["Please enter a valid email."
      password: ["Your password must contain at least 6 characters."]
    }
  }
}
`