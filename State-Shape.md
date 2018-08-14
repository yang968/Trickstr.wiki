```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "JonSnow",
        title: "King of the North",
        description: "I know everything",
        postIds: [3,124,5],
        likes: [2,4,15]
      },
      2: {
        id: 2,
        username: "MichaelScarn",
        title: "Let's all do the scarn!",
        description: "Blog level midnight",
        postIds: [15, 684],
        likes: [3,5,16]
      }
    },
    posts: {
      1: {
        id: 1,
        userId: 1,
        post_type: text,
        title: "Let's get schwifty!",
        description: "Wubba Lubba Dub Dub",
        reblogIds: [123,3534],
        tagIds: [3,124,5],
        attachments: [],
        likes: [2,4,15]
      },
      2: {
        id: 2,
        userId: 2,
        post_type: photo,
        title: "That time at the office",
        description: "When Kevin dropped his chili",
        reblogIds: [4,34],
        tagIds: [1,2],
        attachments: ["https://youtu.be/MP6FWizMJDQ"],
        likes: [2,4,15]
      },
      3: {
        id: 3,
        userId: 3,
        post_type: link,
        title: "Rickmancing the infinity stones",
        description: "Don't tell Thanos",
        reblogIds: [],
        tagIds: [],
        attachments: ["https://youtu.be/nyVOi3X53bk"]
        likes: [2123,4123,1]
      },
      4: {
        id: 4,
        userId: 4,
        post_type: quote,
        title: "Identity theft is a serious crime, Jim!",
        description: "Dwight Schrute",
        reblogIds: [101, 29],
        tagIds: [134, 8],
        attachments: [],
        likes: [15,4224,254]
      }
    },
    Follows: {
      1: {
        userId: 1,
        followerId: 2,
      },
      2: {
        userId: 2,
        followerId: 1,
      },
      3: {
        userId: 1,
        followerId: 3,
      },
    },
    Likes (keys are post_ids): {
      1: {
        userId: 1,
        postId: 2,
      },
      2: {
        userId: 2,
        postId: 3,
      },
    },
    Reblogs: {
      1: {
        userId: 1,
        postId: 3,
        description: "This was my idea",
        tagIds: [134, 8],
      },
      2: {
        userId: 3,
        postId: 3,
        description: "Nothing is original in the interwebs",
        tagIds: [112, 18],
      },
    },
    Tags: {
      1: {
        id: 1,
        name: "lol",
        postIds: [12321,1232],
      },
      2: {
        id: 2,
        name: "wtf",
        postIds: [1221,1232],
      },
    },
    Taggings: {
      1: {
        tagId: 1,
        postId: 2,
      },
      2: {
        tagId: 2,
        postId: 3,
      },
    }
  },
  session: {
    currentUser: {
      userId: 1,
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
  errors: ["Invalid Password"]
}
```