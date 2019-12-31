# Notes

## For fun:

### Mood Swing Rework

Code Reuse:
- <del> fix filter adapter
- <del> group all constance one place
- <del> group moodtype image set up to Utility class
- <del> group mood name set up to utility class


- change imagebox to also store location cache
- server
- <del> observer
- polish and fix bugs surround main activity (need to dig into life cycles and saveInstance)
- button viberation/ beep
- long press
- error handling: roll back when failed upload

Traffic: 
- <del> make communicator offline to reduce traffic </del> (now partially offline)
- implement local database to fully offline local data
- design a local storage system to store moodData and possibly image data

New Functionalities:
- new functionality: social feature/commet
- rework following page (search functionality)
- rework profile page, with profile photo
- new functionality: display image on adapter

Map
- map rework, cluster and dynamic camera
- redesign mood edit

Firestore
- firestore rules


# WE DONE IT!!! 

### Friday:
* **(done)** <del> add a color state for each moodtype
* **(done)** <del> prompt user - editing location feature
* **(done)** <del> prompt user - sweep deletion
* **(done)** <del> test storage. - delete.
* **(done)** <del> functionality - delete a image before upload. (in editmood, delete a image)
* **(done)** <del> camera permission bug. (location permission should also be checked before enter cam)

* **(done)** <del> UI mockup
* **(done)** <del> UI boards

### Known bugs:
* **(fixed)** <del>(Part4) MainAcivtivity Fragment back stack bug. need to clear stack when switching between "history" and "following"
* **(fixed)** <del>(Part4) adding location in newMoodAct is bugged when google play services is down.
* **(fixed)** <del>the time and date of a moodEvent is created by using local machine clock. should use timestamp field
* **(fixed)** <del>overlay fragment (moodDetailed frag for moodhistory and following) needs to block click to frag layout underneath it.

### upload Image:
* **(done)** <del>prompt for image upload from device
* **(done)** <del>UI modification.

### Map
* **(done)** <del>to a fragment
* **(done)** <del>address string. need to be generated with geo location
* **(done)** <del>error handling - (1. no google play 2. gps is off 3. user deny location permission)
* **(done)** <del>weird error msg (not important)
* **(done)** <del>improve location info handling in adding Activity
* **(done)** <del>ustom map style using provided google api
* **(done)** <del>for following screen(should be able to reuse fragment)
* **(done)** <del>display custom emoticon and basic info
* **(done)** <del>when click an event on map, open a fragment display detailed moodEvent info (maybe even provide some editing feature)

### communicator
* make moodList operations local to reduce the cost. 

### UI
* **(fixed)** <del>more moodType and emoticon
* **(fixed)** <del>add a more direct color representation for each moodType
* **(fixed)** <del>find a natural way to show more optional mood field on a moodEvent card
* **(fixed)** <del>really small screen size can produce unwanted UI layout (when height is half, adding button will overlay other buttons)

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



