# Sample State 

```JavaScript
# Sample State 
{
  entities: {
    user: {
      1: {
        id: 1,
        email: "jon@jon.com"
        body: "bluebirds like blueberries",
        author_id: 11,
      },
      2: {
        id: 2,
        email: "jeff@jon.com"
        body: "bluebirds like blueberries",
        author_id: 11,
      },
    },
    photo: {
      1: {
        id: 1,
        user_id: 1
        title: "Landscape Beauty",
        description: "I captured this shot with my favorite camera. Enjoy!",
        photo_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        album_id: 1
      },
      2: {
        id: 2,
        user_id: 1
        title: "Fall Colors",
        description: "This is one of my favorite vacation photos.",
        photo_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        album_id: 1
      },
      3: {
        id: 3,
        user_id: 2
        title: "AJ",
        description: "AJ sitting on a bench.",
        photo_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        album_id: 2
      },
      4: {
        id: 5,
        user_id: 2
        title: "Woody Chopping",
        description: "A picture of my friend chopping down a tree.",
        photo_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        album_id: 2
      }
      
    },
    photoalbums: {
      1: {
        // need to update this join table 
        photo_id: 1,
        album_id: 1
      }
    
    comments: {
      1: {
        id: 1,
        photo_id: 1,
        user_id: 1,
        body: "great photo!"
      },
      2: {
        id: 1,
        photo_id: 2,
        user_id: 1,
        body: "great photo!"
      },
      albums: {
        1: {
          id: 1,
          name: "Spring Album",
          user_id: 1, 
          description: "Spring pictures",
          body: "This album is about spring. Warm colors and spring flavors. Enjoy!"
          photo_id: [1,2]
        },
        2: {
          id: 2,
          name: "Fall Album",
          user_id: 1,
          description: "Fall pictures",
          body: "This album is about spring. Warm colors and spring flavors. Enjoy!".
          photo_id: [3, 4]
        }
  
      },
      tags: {
        1: {
          id: 1,
          photo_id: 1,
          user_id: 1
          body: "minimalist"
        }
        2: {
          id: 2,
          photo_id: 1,
          user_id: 1
          body: "fall"
        },
        3: {
          id: 3,
          photo_id: 2,
          user_id: 2
          body: "blue"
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