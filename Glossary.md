# People

### Participants/User
Any person or organization that uses MoodSwing.

### Follower
Someone(Another user) who has subscribed user and is receiving updates on user's recent mood event.

### Following
Someone(Another user) who a user is subscribed to and is receiving updates of their mood.

# Mood Profile

### Mood 
Mood is referring to a real-life emotion. For example, Happy, Sad, Angry , etc.. This is the main way of communication in this app, as the app allows you to display your mood.

### Mood Event
A Mood Event is a collection of information. Besides the mood, a mood event contains additional information of date, time, reason, social situation, geo location, and photograph.
If a user wants adds Mood to their page, they post a Mood Event. If a user wants to update their Mood, they update the Mood Event.

### Time and Date
The Time and Date when a mood event happens.

### Location
Where the mood event happens.

### Reason
A brief (3 words) textual explanation of a mood event.

### Social Situations
It specifies if the mood occurred alone, with another person, with a group of people, or in a crowd.

### Photograph
A photo related to the mood event.

### Publisher
The user who publishes a Mood

# User profile
### User email
A unique email that is used to regiester MoodSwing account

### UID
An unique auto generated ID for every account. It is part of the matedata from firebase auth. 

### Username
A unique identifier which represents a user.

### Password
Password used for login.

# Process

### Register
Create new user profile for a new user.

### Login
The action where the system identifying the user by username and password.

### Add Mood
Adding a new mood event.

### Delete Mood
The deletion of selected Mood(s).

## Following

### Following
Someone the user is subscribed to and is receiving updates of their most recent mood event.

### Following Request
The Follow Request Option sends a notification to the receiving user, asking if they will allow the sending user to see their mood status.

### Accepting a Request
The Accept Request Option appears on the receiving user's app after a Follow Request has been sent. It allows the receiving user to make the sending user into a Follower.

### Rejecting Request
The Reject Request Option appears on the receiving user's app after a Follow Request has been sent. It refuses the Follow Request and doesn't allow the sending user to see the receiving user's mood.

# View

### Login Screen
The screen allowed users to sign in by input password and username.
A sign-up button allowed users to register a new account.

### Registration Screen
The registration screen is where the User will create an account to be able to use MoodSwing. 

### Mood History
The mood history is the ‘home page’. This is the first thing Users will see upon logging in. It will also show a history of all previous mood events.

### My Profile Screen
The My Profile Screen is the standard profile screen. Here the user can view and edit their own profile.

### Mood Event Screen
Mood Event Screen has the detailed view of a mood event. It contains all the information that user has entered for a mood event.

### Add/Edit Mood Screen
This screen is where the functionality for editing and adding Mood Events will be available to Users. It allows you to fill every option that would fill up a Mood Event.

### Following Recent Mood Screen
This screen contains a list of the most recent mood event from the people you are following.

### Following Management Screen
This screen allows user to send following request to another user, manage following request from other users, and unfollow a user.

### Map Screen
This screen will display all the mood events that has a deo location on the map. user can click on a mood event to get the detailed view.

# Firestore Data Structure Naming:
## Collections:
### users
a collection contains documents of users
### MoodEvents:
a sub collection inside a user doc contains documents of user's mood events
### following:
a sub collection inside a user doc contains documents of users that they are following
### followingMoodList:
a sub collection inside a user doc contains documents of the most recent mood event from every user in following collection
### permittedList
a sub collection inside a user doc contains documents of users that have been granted permission for following current user
### mailbox
a sub collection inside a user doc contains documents of following requests

