<pre>
{ 
  entities: {
    spots: {
      1: {
        id: 1,
        title: "Cabin in the Woods",
        lat: 40.730610,
        long: -73.935242,
        description: "Located within 60 minutes of the city!",
        review_ids: [1,3,4,6],
        price: 100,
        hostID: 1,
        campfire: true,
        toilet: true,
        pets_allow: true,
        kitchen: false,
        table: false,
        bins: false,
        water: true,
        shower: true,
        wifi: true,
        check_in: "14:00",
        check_out: "11:00",
      },
    },
    reviews: {
      1: {
        id: 1,
        body: "best, camping, ever!",
        recommend: 'Recommend',
        author_id: 2,
        listing_id: 1,
      },
      2: {
        id: 2,
        body: "stream was too noisy!",
        recommend: 'Not Recommend',
        author_id: 1,
        listing_id: 1,
      },
    },
    users: {
      1: {
        id: 1,
        username: "smokey_bear",
        email_address: smokey_the_bear@bearmail.com,
        hosted_spot_id: [1],
        approved_visitor_id: [2],
        visited_spot_id: [2],
        approved_booking: [],
        denied_booking: [],
        pending_booking: [],
        review_id: [1],
      },
      2: {
        id: 2,
        username: "yogi_bear",
        email_address: yogi_the_bear@bearmail.com,
        hosted_spot_id: [2],
        approved_visitor_id: [1],
        visited_spot_id: [1],
        approved_booking: [],
        denied_booking: [],
        pending_booking: [],
        review_id: [2],
      }
    }
    booking: {
      1: {
        id: 1,
        spot_id: 1,
        guest_id: 2,
        host_id: 1,
        dates: 1,
        num_guests: 2,
        booked_price: 75,
        status: 'PENDING',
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