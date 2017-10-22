# Sample State

```
{
  entities: {

    show: {

      1: {
        id: 1,
        type: "Musical",
        title: "Hamilton",
        year: 2015,
        theater: "Richard Rogers Theatre",
        critics_consensus: "One of the greatest shows of a generation",
        critic_score: [7,42,47],
        audience_score: [10,23,52]
      },

      2: {
        id: 2,
        type: "Musical",
        title: "Phanton of the Opera",
        year: 1988,
        theater: "Majestic Theatre",
        critics_consensus: "The longest running show on Broadway",
        critic_score: [8],
        audience_score: [11,28,29]
      },

      3: {
        id: 3,
        type: "Play",
        title: "Michael Moore: The Terms of My Surrender",
        year: 2017,
        theater: "Belasco Theatre",
        critics_consensus: "Eyeopening look at American Politics",
        critic_score: [9, 14, 50],
        audience_score: [12, 90, 102]
      },

    },

    users: {

      4: {
        id: 4,
        username: "karatekid",
        shows_to_see: [46, 102, 99],
      }

      5: {
        id: 5,
        username: "IloveTHEATER",
        shows_to_see: [33, 81],
      },

      6: {
        id: 6,
        username: "dramageek",
        shows_to_see: [31, 107, 100],
      },
    },

    critic_review: {

      7: {
        id: 7,
        show_id: 1
        author_name: "Ben Brantley",
        publication: "New York Times"
        title: "Young Rebels Changing History and Theater",
        body: "Here is the body of this review...",
        score: 100
      }

      8: {
        id: 8,
        show_id: 2
        author_name: "Joe Shmoe",
        publication: "New York Post"
        title: "Man in a mask? Count me in!",
        body: "Here is the body of this review...",
        score: 97
      }

      9: {
        id: 9,
        show_id: 3
        author_name: "Benny Moderate",
        publication: "Indie Theater Blogger"
        title: "Is anybody else tired of Michael Moore",
        body: "Here is the body of this review...",
        score: 63
      }
    },

    user_review: {

      10: {
        id: 10,
        show_id: 1
        author_name: "Josh Peterson",
        body: "Here is the body of this review...",
        score: 100
      }

      11: {
        id: 11,
        show_id: 2
        author_name: "Craig Roberts",
        body: "Here is the body of this review...",
        score: 25
      }

      12: {
        id: 12,
        show_id: 3
        author_name: "Lisa Frank",
        body: "Here is the body of this review...",
        score: 88
      }
    }
  },

  ui: {
    // I know I'm going to need something here for my search bar
    // but I don't know what
  },

  errors: {
    login: ["Incorrect username/password combination"],
    review: ["Body cannot be blank"]
  },
  
  session: {
    current_user{
       id: 5,
       username: "IloveTHEATER",
    }
  }
}
