```javascript
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "hop_head",
        firstName: "Peter",
        lastName: "Parker",
        email: "hophead@gmail.com       
      },
      25: {
        id: 25,
        username: "beerlover23",
        firstName: "Mary-Jane",
        lastName: "Watson",
        email: "mjw@gmail.com
      }
    },
    beers: {
      1: {
        id: 1,
        name: "Nuttiest Brown Ale ",
        breweryId: 3,
        description: "Malty goodness brewed with cacao nibs and plenty of nuts",
        type: "Brown Ale",
        abv: 6.7
      },
      6: {
        id: 6,
        name: "Razzle Dazzle Blue-Raspberry Sour",
        breweryId: 14,
        description: "Local award winning sour loaded with berries makes this more sweet than sour",
        type: "Sour Ale",
        abv: 4.9
      },
    },
    checkins: {
      11: {
        id: 11,
        userId: 1,
        beerId: 6,
        description: "Best sour ale in a while! Diggin it!",
        rating: 4
      },
      3: {
        id: 3,
        userId: 2,
        beerId: 1,
        description: "Not as good as I expected.",
        rating: 2,
        location: "Berkeley, CA"
      },
    }
    breweries: {
     3: {
        id: 3,
        name: "Basement Brewing",
        description: "First came the kit brewing, now we're pumping out beers faster than we can share them.",
        location: "Mission District, San Francisco, CA"
      },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    beerForm: ["Beer name cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```