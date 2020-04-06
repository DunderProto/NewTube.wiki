```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "iLoveChickens",
        firstName: "Matthew",
        lastName: "Kim",
        ownedVideoIds: [1,2,3],
        likedVideosIds: [4, 5],
      },
      2: {
        id: 2,
        username: "HardstuckSilverFour",
        firstName: "Dylan",
        lastName: "Wong",
        ownedVideosIds: [4,5,6],
        likedVideosIds: [1, 2, 3],
      },
      3: {
        id: 3,
        username: "PlayStationLover",
        firstName: "William",
        lastName: "Shakespeare",
        ownedVideosIds: [7, 10],
        likedVideosIds: [11, 22, 33],
      }
    },
    videos: {
      31: {
        id: 31,
        title: "How to climb out of Bronze",
        description: "The only League video you need to see.",
        views: 230000,
        dislikes: 1
      },
      55: {
        id: 55,
        title: "How to climb out of Silver",
        description: "No, THIS is the only League video you need to see.",
        views: 230001,
        dislikes: 2
      }
    },
    comments: {
      10: {
        id: 10,
        videoId: 11,
        body: "Wow, this video really helped me climb from Bronze 4 to Bronze 3!",
      },
      11: {
        id: 10,
        videoId: 11,
        body: "This video made me drop from Iron 3 to Iron 4. 0/5",
      },
      12: {
        id: 10,
        videoId: 25,
        body: "What the heck is League of Legends?",
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videoForm: ["Title of the video cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```