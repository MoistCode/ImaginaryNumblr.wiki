## Sample State
```JavaScript
    {
      entities: {
        users: {
          1: {
            id: 1,
            username: "cowman92",
            blogUrl: "www.imaginarynumblr/users/1",
            profileImageUrl: "www.imapicture.com/312",
            currentUserFollow: true,
            followerCount: 324
          }
        },
        blogs: {
          5: {
            id: 5,
            author: {
                id: 1,
                username: "kingofcows",
                profileImageUrl: "www.kingofcows.com"
            },
            blogType: "photo",
            imageUrl: "www.imanuploadedphoto.com",
            body: "Here is a photo of PI",
            currentUserLikes: false,
            likeCount: 83
          }
          7: {
            id: 7,
            author: {
                id: 94,
                username: "moistman91",
                profileImageUrl: "www.sodamnmoist.com"
            },
            blogType: "video",
            videoUrl: "www.linktovideo.com",
            body: "Seduction by mathematics",
            currentUserLikes: false,
            likeCount: 1
          }
          10: {
            id: 10,
            author: {
                id: 42,
                username: "redbullman",
                profileImageUrl: "www.givesyouwings.com"
            },
            blogType: "text",
            body: "I am the body of the blog. Insert LaTeX here",
            currentUserLikes: true,
            likeCount: 92
          },
          13: {
            id: 13,
            author: {
                id: 62,
                username: "lulz",
                profileImageUrl: "www.lawlcat.com"
            },
            blog_type: "gif",
            gifUrl: "www.imagiflink.com",
            body: "",
            currentUserLikes: true,
            likeCount: 92
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        signup: ["Username/password cannot be blank"],
        blog_form: ["Blog image url cannot be blank"]
      },
      session: {
        current_user: {
            id: 10,
            username: "moistie",
            profile_img_url: "www.currentuseravatar.com"
        }
      }
    }
```