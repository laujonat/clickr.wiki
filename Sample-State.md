# Sample State 

```{
  entities: {
    user: {
      1: {
        id: 1,
        email: "jon@jon.com"
        body: "bluebirds like blueberries",
        authorId: 11,
        likes: 12,
        currentUserLikes: false
      },
      2: {
        id: 2,
        email: "jeff@jon.com"
        body: "bluebirds like blueberries",
        authorId: 11,
        likes: 12,
        currentUserLikes: false
      },
    },
    photo: {
      0: {
        id: 0,
        user_id: 1
        description: "landscapes",
        photo_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        album_id: 2
      }
      1: {
        id: 1,
        user_id: 2
        description: "autumn",
        photo_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        album_id: 1
      }
    },
    photoalbums: {
      1: {
        // need to update this join table 
        photo_id: 1,
        album_id: 1
      }
    
    comment: {
      11: {
        id: 11,
        photo_id: 1,
        user_id: 1,
        body: "great photo!"
      }
      23: {
        id: 11,
        photo_id: 2,
        user_id: 1,
        body: "great photo!"
      },
      album: {
        11: {
          id: 11,
          name: "Spring Album",
          user_id: 1, 
          description: "Spring pictures",
          photo_id: [1,2]
          
      },
      tag: {
        11: {
          id: 11,
          photo_id: "blue_macaw",
          user_id: 1
          body: "minimalist"
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signupform: ["email cannot be blank"],
  },
  session: {
    currentUser: {
      id: 57,
      email: "jon@jon.com"
    }
  }
}
```