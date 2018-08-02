```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "JonSnow",
        title: "King of the North",
        description: "I know everything",
        post_ids: [3,124,5],
      },
      2: {
        id: 2,
        username: "MichaelScarn",
        title: "Let's all do the scarn!",
        description: "Blog level midnight",
        post_ids: [15, 684],
      }
    },
    posts: {
      1: {
        id: 1,
        userId: 1,
        type: text,
        title: "Let's get schwifty!",
        description: "Wubba Lubba Dub Dub",
        reblog_ids: [123,3534],
        tag_ids: [3,124,5],
      },
      2: {
        id: 2,
        userId: 2,
        type: photo,
        title: "That time at the office",
        description: "When Kevin dropped his chili",
        reblog_ids: [4,34],
        tag_ids: [1,2],
      },
      3: {
        id: 3,
        userId: 3,
        type: link,
        title: "Rickmancing the infinity stones",
        description: "Don't tell Thanos",
        reblog_ids: [],
        tag_ids: [],
      },
      4: {
        id: 4,
        userId: 4,
        type: quote,
        title: "Dwight Schrute",
        description: "Identity theft is a serious crime, Jim!",
        reblog_ids: [101, 29],
        tag_ids: [134, 8],
      }
    },
    postMedia: {
      1: {
        id: 1,
        postId: 2,
        url: "https://youtu.be/MP6FWizMJDQ",
        type: photo,
      },
      2: {
        id: 2,
        postId: 3,
        url: "https://youtu.be/nyVOi3X53bk",
        type: link,
      },
    },
    Follows: {
      1: {
        id: 1,
        userId: 1,
        followerId: 2,
      },
      2: {
        id: 2,
        userId: 2,
        followerId: 1,
      },
      3: {
        id: 3,
        userId: 1,
        followerId: 3,
      },
    },
    Likes: {
      1: {
        id: 1,
        userId: 1,
        postId: 2,
      },
      2: {
        id: 1,
        userId: 2,
        postId: 3,
      },
    },
    Reblogs: {
      1: {
        id: 1,
        userId: 1,
        postId: 3,
        description: "This was my idea",
        tag_ids: [134, 8],
      },
      2: {
        id: 1,
        userId: 3,
        postId: 3,
        description: "Nothing is original in the interwebs",
        tag_ids: [112, 18],
      },
    },
    Tags: {
      1: {
        id: 1,
        name: "lol",
        post_ids: [12321,1232],
      },
      2: {
        id: 2,
        name: "wtf",
        post_ids: [1221,1232],
      },
    },
    Taggings: {
      1: {
        id: 1,
        tagId: 1,
        postId: 2,
      },
      2: {
        id: 4,
        tagId: 2,
        postId: 3,
      },
    }
  },
  session: {
    currentUser: {
      userId: 1,
      username: Jon Snow,
      title: King of the North,
      description: I know everything,
    }
  },
  ui: {
    imageAlignment: cube/linear/fluidGrid,
    notifications: {
      1: {
        message: "MichaelScarn has started following you!"
      }
    },
    loading: true/false,
  },
  errors: {
    1: {
      title: "Invalid Password",
      message: "Please try again :(",
    }
  }
}
```