# Facebook

## Key Functionalities
1. User Registration & Login
2. News Feed (View Posts)
3. Create Post (text, image, video)
4. Like, Comment, Share
5. Messaging (Messenger integration)
6. Friend Requests / Connections
7. Notifications System


## Navigation Flow (Important)
1. Login
    --> Located at center of homepage
    --> Enter email & password → Login button
2. News Feed
    --> Automatically loads after login
    --> Accessible via top navigation bar (Home icon)
3. Create Post
    --> Found at top of News Feed (center panel)
4. Messages
    -- Top-right corner → Messenger icon
5. Friend Requests
    --> Top bar 
        --> people icon
6. Notifications
    --> Top-right 
        --> bell icon


## 3 functionalities, with 2 scenarios and their corresponding steps.

### Functionality 1: User Login

#### Scenario 1: Successful login

Feature: Facebook Login

Scenario: Successful login with valid credentials
    Given: the user is on the login page
    When: the user enters a valid email and password
    And: clicks on the login button
    Then: the user should be restricted to the homepage


#### scenario 2: Failed login

Feature: Facebook Login

Scenario: Login with invalid credentials
    Given: the user is on the login page
    When: the user enters incorrect email or password
    And: clicks the login button
    Then: an error message should be displayed


### Functionality 2: Create Post
#### Scenario 1: Successful post creation

Feature: Create Post

Scenario: User creates a text post
  Given: the user is logged in
  When: the user creates/writes a post
  And: clicks the post button
  Then: the post should appear on the timeline


#### Scenario 2: Empty Post

Feature: Create Post

Scenario: User tries to post empty content
  Given: the user is logged in
  When: the user clicks the post button without entering content
  Then: the post should not be created


### Functionality 3: Send a Friend Request

#### Scenario 1: Send request

Feature: Friend Request

Scenario: User sends a friend request
  Given: the user is viewing another user’s profile
  When: the user clicks "Add Friend"
  Then: a friend request should be sent

#### Scenario 2: Cancel request

Scenario: User cancels a friend request
  Given: the user has sent a friend request
  When: the user clicks "Cancel Request"
  Then: the friend request should be removed