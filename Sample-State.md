## Sample State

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
            author_id: 1,
            type: "photo",
            img_url: "www.imanuploadedphoto.com",
            body: "Here is a photo of PI",
            current_user_like: false,
            like_count: 83
          }
          7: {
            id: 7,
            author_id: 9,
            type: "video",
            video_url: "www.linktovideo.com",
            body: "Seduction by mathematics",
            current_user_like: false,
            like_count: 1
          }
          10: {
            id: 10,
            author_id: 7,
            type: "text",
            body: "I am the body of the blog. Insert LaTeX here",
            current_user_like: true,
            like_count: 92
          },
          13: {
            id: 13,
            author_id: 62,
            type: "gif",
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

      },
      session: {
        id: 10,
        username: "moistie",

      }
    }