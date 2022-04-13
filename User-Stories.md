## Landing Page
  This is the page that users see prior to signing in

* Not signed in users will see the landing page, which contains a log in form, a link to a sign up form, and a demo user button
* Not signed in users will not be able to access any other features on the site until they sign in
* Signed in users will have access to all functionalities of the site

## Sign In
  Signed in users will have access to all app functionalities

* Landing page will show a sign in form that will have have a link ("Don't have an account?") that will lead to the sign up form
* The sign in form will ask for a valid username and password
* Error messages will render if:
    * user inputs blank field
    * inputted credentials are incorrect
* When users successfully enter valid credentials and click the "Log In" button, they will be redirected to the gameboard area
* Once signed in, users will see:
    * A nav bar with a replay page, a browse all games page, and a logout button
    * A game board in the center of the screen, with the players sprite on the right of it, and the users total wins, losses, and draws right under the sprite

## Sign Up
  Unregistered users can sign up via a sign up form
* Once the user navigates to the sign up form, there will be a link ("Already have an account?") that will lead them back to the sign in form
* Sign up acceptance criteria includes:
    * A valid email address that includes '@' and '.' with no spaces
    * A username
    * A password that has at least 6 characters
    * The confirm password field must match the first password field
    * A field to choose the sprite ID that they would like for their profile (preset of 3 male and 3 female sprites)
* If any sign up acceptance criteria is not met, errors will display, and the form is then re-rendered with the user's filled fields to edit. 
* After fulfilling acceptance criteria and clicking the "Sign Up" button, an account is created and the user is signed in with created credentials 

## Demo User
  If users do not have an account and do not want to create an account, they can log in as a demo user to explore the site's functionality 
* A demo user login button is available on the log in page

## Gameboard Area
  Users are able to play games of omok
* Once logged in, users are immediately brought to the gameboard area
    * The gameboard area is a grid, and players can click intersections on the grid to place their pieces turn by turn
* To win a game, players must successfully place 5 of their pieces in a row horizontally, vertically, or diagonally
    * If the board fills with no 5 pieces in a row, the game will automatically draw
* The gameboard area will have the player(s) [max 2] sprites displayed, as well as their total wins, losses, and draws displayed right under the sprite
* Players are able to call draws to the game, but will not be able to restart
* Players are able to forfeit the game by pressing the "Give up" button

### BONUS
* Players are able to recall their most recent move
    * This recall of a move will only proceed if the other player agrees to it
* Players can choose to play against a friend on another browser
    * Players moves have a time limit, the move is skipped when time limit is reached
* Players can choose to play with a bot to test their skills

## Replays
  Users can replay a game move by move
* Users are able to browse all games in the database in a "browse recent games" page, which can be accessed through the nav bar menu
* Users are able to access their own game replays, which can be accessed through the nav bar menu
* The Replay page will display a list of games that the user has played
* Users are able to select a game and click through each move of the game, which will be displayed on a gameboard grid
* Users are able to delete their own replay from the replay's page

### BONUS
* Users are able to change their own replay from public to private from the replay's page
    * When a user changes their replay to private, their name on the game will be changed the unknown on the other player's replay profile
    * The game will not be shown on the user's public replay display page

## Comments
  Users can leave comments on replays
* Users are able to leave comments under their own replays
* Users are able to leave comments under other users' replays
* Users are able to edit and delete their own comments