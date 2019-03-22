` {`
  `entities: {`
    `spots: {`
      `1: {`
        `id: 1,`
        `title: "Cabin in the Woods",`
        `location: "New York",`
        `hostID: 1,`
      `},`
      `2: {`
        `id: 2,`
        `title: "Rustic Cabin",`
        `location: "New Jersey",`
        `hostID: 2,`
      `},`
      `3: {`
        `id: 3,`
        `title: "Glamping!",`
        `location: "Vermont",`
        `hostID: 2,`
      `}`
    `},`

    `reviews: {`
      `1: {`
        `id: 1,`
        `body: "best, camping, ever!",`
        `hostID: 1,`
      `},`
      `2: {`
        `id: 2,`
        `body: "stream was too noisy!",`
        `hostID: 2,`
      `},`
    `},`

    `users: {`
      `1: {`
        `id: 1,`
        `username: "smokey_bear",`
        `authorIds: [1, 2],`
        `imgUrl: "https://www.smokeybear.com/images/logo-smokey-social.png"`
      `},`
      `2: {`
        `id: 2,`
        `username: "yogi_bear",`
        `authorIds: [3, 4],`
        `imgUrl: "https://www.lazyriverny.com//wp-content/uploads/sites/8/2017/05/0-yogi-1.jpg"`
      `}`
    `}`
  `},`

  `ui: {`
    `loading: true/false`
  `},`

  `errors: {`
    `login: ["Incorrect username/password combination"],`
    `reviewForm: ["Review body cannot be blank"],`
  `},`

  `session: { currentUserId: 1 }`
`}`