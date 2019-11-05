# Sample State
```javascript
{
  entities:  {
    users:  {
      15:  {
        id: 15,
        name: "shakshuka_fiend",
        email: "shakashaka@food.com"
      },
      32:  {
        id: 32,
        name: "garlic_breed",
        email: "garlick@herbfresh.com"
      }
    },
    recipes:  {
      54:  {
        id: 54,
        title: "29-Minute Shakshuka with Coconut Milk",
        rating: 4,
        body: "Shakshuka, the medley of flavors you didn\'t know you were missing",
        author_id: 5
      }
    },
    comments:  {
      3:  {
        id: 3,
        rating: 5,
        body: "amazing recipe! :) my husband loved it",
      },
      15:  {
        id: 5,
        rating: 1,
        body: "it's not 100% authentic if it uses greek yogurt!",
      }
    },
    tags:  {
      6:  {
        id: 6,
        name: "egg"
      },
      7:  {
        id: 7,
        name: "garlic"
      },
      8:  {
        id: 8,
        name: "onion"
      }
    }
  }
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Body can't be blank"],
  },
  session: { currentUserId: 25 }
}
```