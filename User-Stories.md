Stuff

# as an unauthorized user I want to be able to create an account
# as an unauthorized user I want to be able to log in to my account

* will the user use a username or email address to log in?
    * user will login via username and password
* what routes should we use for log in?
    * User will login via `/login` route
* Where should the user be redirected after login?
    * users will be redirected to `/users/:id`
* Will we allow OAuth authentication via a third party?
    * no
* What happens if the user doesn't exist yet?
    * Display the message Invalid Login :( please try again.
* What happens if the user enters the wrong password?
    * Display the message Invalid Login :( please try again.
* Should this story include allowing a user to reset their password?
    * Not yet -- maybe in a future story
* Should logging in use session-based or use token-based authentication?
    * We will use token-based auth for now



