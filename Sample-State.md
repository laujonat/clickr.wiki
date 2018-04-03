# Sample State 

```JavaScript
# Sample State 
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "jon@jon.com",
        username: "laujonat",
        fName: "Jonathan",
        lName: "Lau",
        avatarUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        photoId: [1, 2],
        commentId, [1, 2]
      },
      2: {
        id: 2,
        email: "alex@alex.com",
        username: "laujonat",
        fName: "Annie",
        lName: "Gu",
        avatarUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        photoId: [3, 4],
        commentId, [3, 4]
      },
    },
    photos: {
      1: {
        id: 1,
        userId: 1
        title: "Landscape Beauty",
        description: "I captured this shot with my favorite camera. Enjoy!",
        photoUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        albumId: 1,
        commentId: [1], 
        tagId: [1, 2]
      },
      2: {
        id: 2,
        userId: 1
        title: "Fall Colors",
        description: "This is one of my favorite vacation photos.",
        photoUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        albumId: 1,
        commentId: [3],
        tagId: [3]
      },
      3: {
        id: 3,
        userId: 2
        title: "AJ",
        description: "AJ sitting on a bench.",
        photoUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        albumId: 2,
        commentId: [4, 5],
        tagId: [1, 2]
      },
      4: {
        id: 5,
        userId: 2
        title: "Woody Chopping",
        description: "A picture of my friend chopping down a tree.",
        photoUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        albumId: 2,
        commentId: [7],
        tagId: [1, 2]
      }
      
    },
    photoalbums: {
      1: { 
        photoId: 1,
        albumId: 1
      }
    
    comments: {
      1: {
        id: 1,
        photoId: 1,
        userId: 1,
        body: "great photo!"
      },
      2: {
        id: 1,
        photoId: 2,
        userId: 1,
        body: "great photo!"
      },
    albums: {
      1: {
        id: 1,
        name: "Spring Album",
        userId: 1, 
        description: "Spring pictures",
        body: "This album is about spring. Warm colors and spring flavors. Enjoy!"
        photoId: [1,2]
      },
      2: {
        id: 2,
        name: "Fall Album",
        userId: 1,
        description: "Fall pictures",
        body: "This album is about spring. Warm colors and spring flavors. Enjoy!".
        photoId: [3, 4]
      }

    },
    tags: {
      1: {
        id: 1,
        photoId: 1,
        userId: 1
        body: "minimalist"
      }
      2: {
        id: 2,
        photoId: 1,
        userId: 1
        body: "fall"
      },
      3: {
        id: 3,
        photoId: 2,
        userId: 2
        body: "blue"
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