# Example Slices of State

## State when not logged in, but can still view rotation and items
```
{
  users: {},
  items: {
    currentShop: {
      date: "",
      featured: [],
      daily: [],
      voteItems: [],
      voteWinners: [],
      sections: []
    },
    itemImages: [],
    upcomingItems: []
  },
  session: {
    currentUserId: null,
    cart: [],
    wishlist: [],
    selectedItem: null
  },
  errors: []
}
```

## After logging in
```
{
  users: {
    "userId": {
      // User info
    }
  },
  items: {
    // Items information
  },
  session: {
    currentUserId: "userId",
    cart: [],
    wishlist: [],
    selectedItem: null
  },
  errors: []
}
```

## After logging out:
```{
  users: {},
  items: {
    // Items information
  },
  session: {
    currentUserId: null,
    cart: [],
    wishlist: [],
    selectedItem: null
  },
  errors: []
}
```

## After clicking on an item
```{
  users: {
    // Users information
  },
  items: {
    // Items information
  },
  session: {
    currentUserId: "userId",
    cart: [],
    wishlist: [],
    selectedItem: "itemId"
  },
  errors: []
}
```

## After adding an item to cart:
```{
  users: {
    // Users information
  },
  items: {
    // Items information
  },
  session: {
    currentUserId: "userId",
    cart: ["itemId"],
    wishlist: [],
    selectedItem: "itemId"
  },
  errors: []
}
```

## After removing an item from cart:
```{
  users: {
    // Users information
  },
  items: {
    // Items information
  },
  session: {
    currentUserId: "userId",
    cart: [],
    wishlist: [],
    selectedItem: null
  },
  errors: []
}
```

## After adding an item to wish list:
```{
  users: {
    // Users information
  },
  items: {
    // Items information
  },
  session: {
    currentUserId: "userId",
    cart: [],
    wishlist: ["itemId"],
    selectedItem: "itemId"
  },
  errors: []
}
```

## After removing an item from wish-list:
```{
  users: {
    // Users information
  },
  items: {
    // Items information
  },
  session: {
    currentUserId: "userId",
    cart: [],
    wishlist: [],
    selectedItem: null
  },
  errors: []
}
```

## After encountering an error:
```{
  users: {
    // Users information
  },
  items: {
    // Items information
  },
  session: {
    currentUserId: "userId",
    cart: [],
    wishlist: [],
    selectedItem: null
  },
  errors: ["error message"]
}
```

## More filled out example:
```{
  users: {
    // User info
  },
  items: {
    byId: {
      "5ab16c0e5f957f27504aa4e4": {
        // Ghoul Trooper data
      },
      // Other items...
    },
    currentShop: {
      date: "2021-07-22T14:00:00.000Z",
      featured: ["5ab16c0e5f957f27504aa4e4", /* other item ids */],
      daily: [/* item ids */],
      voteItems: [/* item ids */],
      voteWinners: [/* item ids */],
      sections: [
        {
          displayName: "Ferrari",
          key: "Ferrari",
          aliases: ["Ferrari", "FerrariB"],
          priority: 81,
          items: ["60f97b052add14ca1135ec8c", /* other item ids */]
        },
        // Other sections...
      ]
    },
    itemImages: [/* Image data */],
    upcomingItems: [/* Upcoming item ids */]
  },
  session: {
    currentUserId: null,
    cart: [],
    wishlist: [],
    selectedItem: null
  },
  errors: []
}
```