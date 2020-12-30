## Register
### As an unauthorized user, I want to be able to create an account, so that I can access my own Quests on QuestTrackr.
### Questions

* Will the user enter a username and an email address to signup?
    * An account can be created with a username 
* Will we confirm their password during signup?
    * Yes
* What routes should we use for signup?
    * `/register` will be our route
* Where should the user be redirected after signup?
    * We will take them to make a quest page
* Will we allow OAuth authentication via a third party?
    * No
* What happens if the user with the username or email already exists?
    * [Placeholder]
* What happens if the user enters the wrong password confirmation?
    * [Placeholder]

### Acceptance Criteria

## Login
### As an unauthorized user, I want to be able to log in to my account, so that I can access my information on QuestTrackr.
### Questions

* Will the user use a username or email address to log in?
    * User will login via username and password
* What routes should we use for log in?
    * User will login via `/login` route
* Where should the user be redirected after login?
    * User will be redirected to `/users/:id`
* Will we allow OAuth authentication via a third party?
    * No
* What happens if the user doesn't exist yet?
    * Display the message Invalid Login :( please try again.
* What happens if the user enters the wrong password?
    * Display the message Invalid Login :( please try again.
* Should this story include allowing a user to reset their password?
    * Not yet -- maybe in a future story
* Should logging in use session-based or use token-based authentication?
    * We will use token-based auth for now

### Acceptance Criteria


