## Sample State
```JavaScript
    {
      entities: {
        users: {
          1: {
            id: 1,
            username: "cowman92",
            blog_url: "www.imaginarynumblr/users/1",
            profile_img_url: "www.imapicture.com/312",
            current_user_follow: true,
            follower_count: 324
          }
        },
        blogs: {
          5: {
            id: 5,
            author: {
                id: 1,
                username: "kingofcows",
                profile_img_url: "www.kingofcows.com"
            },
            blog_type: "photo",
            img_url: "www.imanuploadedphoto.com",
            body: "Here is a photo of PI",
            current_user_likes: false,
            like_count: 83
          }
          7: {
            id: 7,
            author: {
                id: 94,
                username: "moistman91",
                profile_img_url: "www.sodamnmoist.com"
            },
            blog_type: "video",
            video_url: "www.linktovideo.com",
            body: "Seduction by mathematics",
            current_user_likes: false,
            like_count: 1
          }
          10: {
            id: 10,
            author: {
                id: 42,
                username: "redbullman",
                profile_img_url: "www.givesyouwings.com"
            },
            blog_type: "text",
            body: "I am the body of the blog. Insert LaTeX here",
            current_user_likes: true,
            like_count: 92
          },
          13: {
            id: 13,
            author: {
                id: 62,
                username: "lulz",
                profile_img_url: "www.lawlcat.com"
            },
            blog_type: "gif",
            gif_url: "www.imagiflink.com",
            body: "",
            current_user_like: true,
            like_count: 92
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