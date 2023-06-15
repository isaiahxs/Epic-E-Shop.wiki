# User Authentication
## Partial CRUD feature (sign up, log in, demo log in, sign out)

### Models needed:
- Users

### Endpoints needed:

**Get the Current User**

- Method: GET
- URL: /api/session
- Body: none

**Log In a User**

- Method: POST
- URL: /api/session
- Body: [Provide the necessary parameters here]

**Sign Up a User**

- Method: POST
- URL: /api/users
- Body: [Provide the necessary parameters here]

**Bonus: Update User**

- Method: PUT
- URL: /api/users/:userId
- Body: [Provide the necessary parameters here]

**Bonus: Delete User**

- Method: DELETE
- URL: /api/users/:userId
- Body: none

### Components needed:

**UserProfilePage:**

- Renders the page that displays a user's profile information, including their purchased items, wishlist, cart, and user-specific settings.

# Shopping
## Full CRUD feature

### Models needed:
- Users
- Items
- Shop_sections
- Section_items
- Cart

### Endpoints needed:

**Get all Items**

- Method: GET
- URL: /api/items
- Body: none

**Get an Item by ID**

- Method: GET
- URL: /api/items/:itemId
- Body: none

**Add an Item to Cart**

- Method: POST
- URL: /api/cart
- Body: [Provide the necessary parameters here]

**Update Quantity of an Item in Cart**

- Method: PUT
- URL: /api/cart/:cartId
- Body: [Provide the necessary parameters here]

**Delete an Item from Cart**

- Method: DELETE
- URL: /api/cart/:cartId
- Body: none

### Components needed:

**ItemsPage:**
- Renders the page that shows all items available for purchase.

**ItemDetailPage:**
- Renders the page that shows the details of a specific item, including the item description, price, and add to cart button.

**CartPage:**
- Renders the page that shows the user's current cart, including the items in the cart, their quantities, and the total price.

# Wishlist
## Full CRUD feature

### Models needed:
- Users
- Items
- Wishlist

### Endpoints needed:

**Get a User's Wishlist**

- Method: GET
- URL: /api/users/:userId/wishlist
- Body: none

**Add an Item to Wishlist**

- Method: POST
- URL: /api/wishlist
- Body: [Provide the necessary parameters here]

**Update Wishlist Item Priority**

- Method: PUT
- URL: /api/wishlist/:wishlistId
- Body: [Provide the necessary parameters here]

**Remove an Item from Wishlist**

- Method: DELETE
- URL: /api/wishlist/:wishlistId
- Body: none

### Components needed:

**WishlistPage:**

- Renders the page that displays a user's wishlist, including the items and the priority for each item.

# Liking Items
## Full CRUD feature

### Models needed:
- Users
- Items
- Likes

### Endpoints needed:

**See total number of Likes for an Item**

- Method: GET
- URL: /api/items/:itemId/likes
- Body: none

**Like an Item**

- Method: POST
- URL: /api/likes
- Body: [Provide the necessary parameters here]

**Update Like for an Item**

- Method: PUT
- URL: /api/likes/:likeId
- Body: [Provide the necessary parameters here]

**Remove Like for an Item**

- Method: DELETE
- URL: /api/likes/:likeId
- Body: none

### Components needed:

**ItemDetailPage:**

- Renders the page that shows the details of a specific item, including the item description, price, add to cart button, and total number of likes.

# Reminders
## Full CRUD feature

### Models needed:
- Users
- Items
- Reminders

### Endpoints needed:

**Get all Reminders for a User**

- Method: GET
- URL: /api/users/:userId/reminders
- Body: none

**Create a Reminder**

- Method: POST
- URL: /api/reminders
- Body: [Provide the necessary parameters here]

**Update a Reminder**

- Method: PUT
- URL: /api/reminders/:reminderId
- Body: [Provide the necessary parameters here]

**Delete a Reminder**

- Method: DELETE
- URL: /api/reminders/:reminderId
- Body: none

### Components needed:

**RemindersPage:**

- Renders the page that shows all reminders set by the user, including the item for each reminder and the reminder time.

# Bonus CRUD:
# Commenting on Items
## Full CRUD feature

### Models needed:
- Users
- Items
- Comments

### Endpoints needed:

**Get all Comments for an Item**

- Method: GET
- URL: /api/items/:itemId/comments
- Body: none

**Post a Comment for an Item**

- Method: POST
- URL: /api/comments
- Body: [Provide the necessary parameters here]

**Edit a Comment**

- Method: PUT
- URL: /api/comments/:commentId
- Body: [Provide the necessary parameters here]

**Delete a Comment**

- Method: DELETE
- URL: /api/comments/:commentId
- Body: none

### Components needed:

**ItemDetailPage:**

- Renders the page that shows the details of a specific item, including the item description, price, add to cart button, and comments.