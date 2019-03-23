<pre>
{ 
  entities: {
    listing: {
      1: {
        id: 1,
        title: "Cabin in the Woods",
        address: "New York",
        description: "",
        price: "",
        hostID: 1,
        visitor_id: "",
        essentials: "",
        camp_area: "",
        details: "",
        activities: "",
        terrain: "",
        amenities: ""
      },
      2: {
        id: 2,
        title: "Rustic Cabin",
        address: "New Jersey",
        description: "",
        price: "",
        hostID: 2,
        visitor_id: "",
        essentials: "",
        camp_area: "",
        details: "",
        activities: "",
        terrain: "",
        amenities: ""
      },
    },
    reviews: {
      1: {
        id: 1,
        body: "best, camping, ever!",
        author_id: 2,
        listing_id: 1,
      },
      2: {
        id: 2,
        body: "stream was too noisy!",
        author_id: 1,
        listing_id: 2,
      },
    },
    users: {
      1: {
        id: 1,
        username: "smokey_bear",
        email_address: smokey_the_bear@bearmail.com,
      },
      2: {
        id: 2,
        username: "yogi_bear",
        email_address: yogi_the_bear@bearmail.com,
      }
    }
    photos: {
      1: {
        id: 1,
        listingId: 1,
        image_url: './images/tent.jpg'
      }
    },
  },
  ui: {
    modal:
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
</pre>