## Users

### Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

**Scenario:**

- When I'm on the `/signup` page:
  - I would like to enter my email, username, and password on a clearly laid out form.
  - I expect the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality.

**Error Handling:**

- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the specific validations I failed to pass and repopulate the form with my valid entries (except my password).
  - I should be able to try again without needing to refill forms I entered valid data into.

### Log In

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

**Scenario:**

- When I'm on the `/login` page:
  - I would like to enter my email and password on a clearly laid out form.
  - I expect the website to log me in upon successful completion of the log-in form.
    - So that I can seamlessly access the site's functionality.

**Error Handling:**

- When I enter invalid data on the log-in form:
  - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
  - I should be able to try again without needing to refill forms I entered valid data into.

## Demo User

As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

**Scenario:**

- When I'm on either the /signup or /login pages:
  - I can click on a Demo User button to log me in and grant me access as a normal user.
    - So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar.

**Scenario:**

- While on any page of the site:
  - I can log out of my account and be redirected to the main shop page displaying available items.
    - So that I can easily log out to keep my information secure.

## Shop

### Browse Items

As a user, I want to be able to browse items available in the shop.

**Scenario:**

- When I'm on the shop page:
  - I expect to see a list of items available with their images, names, and prices.
  - So that I can explore the shop's offerings and find items I might be interested in.

### View Item Details

As a user, I want to be able to view more details about an item.

**Scenario:**

- When I click on an item in the shop:
  - I expect to be redirected to a page showing more information about the item such as its description, cost, likes, etc.
  - So that I can make an informed decision about whether I'm interested in the item.

## Liking Items

### Like Item

As a logged-in user, I want to be able to like items in the shop.

**Scenario:**

- When I'm viewing an item:
  - I would like to see a "Like" button that allows me to indicate my interest in the item.
  - I expect the number of likes to be updated accordingly.
    - So that I can show support and acknowledgement for the items I like.

### Unlike Item

As a logged-in user, I want to be able to remove my like from an item.

**Scenario:**

- When I'm viewing an item that I have previously liked:
  - I would like to see an "Unlike" button that allows me to remove my like.
  - I expect the number of likes to be updated accordingly.
    - So that I can adjust my engagement with the items.

## Wish-lists

### Add to Wish-list

As a logged-in user, I want to be able to add items to my wish-list.

**Scenario:**

- When I'm viewing an item:
  - I would like to see an "Add to Wish-list" button.
  - I expect the item to be added to my wish-list upon clicking this button.
    - So that I can keep track of items I'm interested in.

### Remove from Wish-list

As a logged-in user, I want to be able to remove items from my wish-list.

**Scenario:**

- When I'm viewing my wish-list:
  - I would like to see a "Remove" button next to each item.
  - I expect the item to be removed from my wish-list upon clicking this button.
    - So that I can manage the items in my wish-list.

## Reminders

### Set Reminder

As a logged-in user, I want to be able to set reminders for upcoming items in the shop.

**Scenario:**

- When I'm viewing an upcoming item:
  - I would like to see a "Set Reminder" button.
  - I expect to be able to set a reminder by clicking this button.
    - So that I don't miss out on items I'm interested in.

### Remove Reminder

As a logged-in user, I want to be able to remove reminders that I have set.

**Scenario:**

- When I'm viewing my reminders:
  - I would like to see a "Remove" button next to each reminder.
  - I expect the reminder to be removed upon clicking this button.
    - So that I can manage my reminders.

## Comments (Bonus Feature)

### Add Comment

As a logged-in user, I want to be able to add comments on items.

**Scenario:**

- When I'm viewing an item:
  - I would like to see an input field where I can enter my comment.
  - I expect to be able to submit my comment by clicking a "Post" button.
    - So that I can share my thoughts and engage in discussions about the item.

### Edit Comment

As a logged-in user, I want to be able to edit my comments on items.

**Scenario:**

- When I'm viewing a comment I made on an item:
  - I would like to see an "Edit" button.
  - I expect to be able to save my changes by clicking an "Update" button.
    - So that I can correct any mistakes or update my comments.

### Delete Comment

As a logged-in user, I want to be able to delete my comments on items.

**Scenario:**

- When I'm viewing a comment I made on an item:
  - I would like to see a "Delete" button.
  - I expect the comment to be removed upon clicking this button.
    - So that I can manage my comments.

## User Profiles (Bonus Feature)

### View Profile

As a logged-in user, I want to be able to view my profile with information such as my wishlist, comments, and liked items.

**Scenario:**

- When I click on my profile link:
  - I expect to be redirected to my profile page showing information about me, and lists of my wish-list, comments, and liked items.
    - So that I can manage my activities on the site.