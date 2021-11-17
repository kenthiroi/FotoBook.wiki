```
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Hajime",
        lastName: "Taniguchi",
      },
      7: {
        id: 7,
        firstName: "Kent",
        lastName: "Hiroi",
        email: "kentokento@kento.com",
        session_token: "siWTsS+gjgSgkYo",
      },
      24: {
        id: 24,
        firstName: "Justin",
        lastName: "Wong",
      }
    },
    posts: {
      1: {
        //regular text post
        id: 1,
        body: "fighting games are something so great",
        authorId: 1,
      },
      2: {
        //post with image
        id: 2,
        body: "this game is so fun!",
        authorId: 24,
        imageURL: "ektKOFodso"
      },
      3: {
        //post with video
        id: 3,
        body: "in the midwest, this how we chant",
        authorId: 50,
        videoURL: "fewtnngSF4jg"
      }
    },
    comments: {
      1: {
        id: 1,
        postId: 1,
        userId: 7,
        body: "Amazing performance at Evo!",
      },
      40: {
        id: 40,
        postId: 2,
        userId: 1,
        body: "Lets play again soon",     
      },
      253: {
        id: 253,
        postId: 3,
        userId: 24,
        body: "This chant is a classic",
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 7,
           chirpId: 1
        },
        2: {
           id: 2, 
           userId: 7,
           chirpId: 2
        }
    },
    friends: {
        1: {
           id: 1, 
           userId: 7,
           friendId: 1,
           isFriend: true
        },
        2: {
           id: 2, 
           userId: 7,
           friendId: 24,
           isFriend: true
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Invalid username credentials"],
    postForm: ["Post/Description cannot be blank"],
  },
  session: { 
    currentUserId: 7 
  }
}
```