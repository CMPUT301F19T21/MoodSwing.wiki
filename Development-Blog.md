# Notes
### Known bugs:
* **(fixed)** <del>(Part4) MainAcivtivity Fragment back stack bug. need to clear stack when switching between "history" and "following"
* (Part4) adding location in newMoodAct is bugged when google play services is down.
* the time and date of a moodEvent is created by using local machine clock. should use timestamp field
* overlay fragment (moodDetailed frag for moodhistory and following) needs to block click to frag layout underneath it.

### upload Image:
* prompt for image upload from device
* compress image, translate to binary (maybe), upload to firestore (modify moodevent class/ or not)
* questions: will this slow down many process that require moodEvent retrival? since each doc can be up to 10mb size
* to prevent slowing down, maybe upload image by using an alternative collection, moodEvent class will store the reference of to that image in the alternative collection. Thus, only retrive image in a seperate process happens in parallel only when needed.
* UI modification.

### Map
* to a fragment
* address string. need to be generated with geo location
* error handling - (1. no google play 2. gps is off 3. user deny location permission)
* weird error msg (not important)
* improve location info handling in adding Activity
* custom map style using provided google api
* for following screen(should be able to reuse fragment)
* display custom emoticon and basic info
* when click an event on map, open a fragment display detailed moodEvent info (maybe even provide some editing feature)

### communicator
* make moodList operations local to reduce the cost. 

### UI
* more moodType and emoticon
* add a more direct color representation for each moodType
* find a natural way to show more optional mood field on a moodEvent card
* really small screen size can produce unwanted UI layout (when height is half, adding button will overlay other buttons)

### Deletion:
* (optional)adding multiple select deletion support
* better prompt msg.

### test cases
* offline UI testing (mock firestore communication by create a mock communicator class)

### documentation
* need to be complete

### Wiki update
* UI mockup need to be updated
* UML for part4

### General
* using observer to oversee data change, instead of firebase event listener (for notifications)

### Following feature:
* **(done)** <del>need modify reg screen make sure username unique, since sending request rely on username
* **(done)** <del>(optional) when sending a request, check if username exist and prompt user to re enter.
* **(done)** <del>need to set up rules so you dont send request to people that are already in your following list (including youself)
* **(done)** <del>adding unfollow feature, so a user can unfollow someone
* (optional) adding drop out feature and a new list in managementscreen showing who is following you, so you can stop someone who is in your permittedList from following
* **(done)** <del>(optional) add a pop up notification fragment on mainactivity, so when the first time there is a new request, user will get a pop window (when they are in mainactivity or as soon as they get back to mainactivity).

### Management Screen:
* add "profile viewing" fragment for every user request and following

### Filter feature (part 4):
* **(done)** <del>implement this feature
* **(done)** <del>solve the conflicts between following and filter feature, (ideas: 1. nest a query in following feature, so it is indipendent of local data 2. hide cardView instead of not creating them)
* **(done)** <del>UI design - a fragment with buttons, each button corresponding to one mood. icon can be imported by vector asserts and then make them all grey.

### Editing feature:
* **(done)** <del>need a better editing solution (maybe a dialogfragment or make detailed mood fragment versatile)



### General:
* clean code, reduce redundancy
* better documentation
* group layout/class to package for better readability
* naming consistency (for views and variables)
* replace naive code with better algorithm



