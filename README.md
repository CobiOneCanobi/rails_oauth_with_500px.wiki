# README

This is a rails app that uses the 500px API to display the most popular photos on the site at the given time.

## Instructions:
1. Clone the app onto your computer.
2. Go to the main directory on the terminal.
3. To view task 1 switch to the `photo_showcase` branch, to view task 2 switch to the `interactions` branch.
4. When first visiting each branch don't forget to run `bundle install`.
5. If you'd like to view the app run `rails server` on your terminal then visit `localhost:3000` on your browser.

## Branches:

**master:**
The master branch contains the initial files needed for this app that all other branches are based off of.

**photo_showcase:**
This branch displays the top 100 popular photos at a given time based on the amount of times the photo has been viewed.

- I chose to sort by times viewed because I think this is the best way to show the most popular photos. Even if the user voted or favourited a photo or didn't do one or the other, the fact is the user decided to view the image on the 500px site. Regardless of the reason even if they like the photo or not, they still decided to learn more about the photo which in term increases its popularity level.

- I decided on a grid layout for the images. As the screen width decrease in size, the amount of photos displayed on a row decreases to the lowest point, where there is one photo per row. I thought this was the best way to maximize screen space while making it more visually appealing for the user.

**interactions**:
This branch implements the same task of the photo_showcase branch with additional features. Users have the ability to sign into their 500px account with the help of OAuth and the 500px API. If the user successfully signs in, the user has the opportunity to vote on a photo and sign out of their account.

- Once the access token is received it's stored as a class variable of a custom class I created called fivehundredpx_api.rb I chose this method based on security reasons. The access token of a user represents a logged in user. The holder of this token can act on the user's behalf with taking actions that the 500px API allows. This shows the importance of this piece of information. There were alternatives I considered to store this item such as a cookie, a session, local storage, or in a back end database but all of these methodoligies have their own weaknesses which a malicious individual can take advantage of. With the implementation I used, the token is gone once the user closes the tab of the page or if the token expires. The token is not being stored anywhere on the browser or in a database I could have created. The first couple of answers to this post provides some useful information: http://security.stackexchange.com/questions/80727/best-place-to-store-authentication-tokens-client-side

**grid_setup:**
In this branch I created a responsive grid layout for the photos. I merged this branch into both the photo_showcase and interactions branch to improve design.

- I decided not to integrate any frameworks or libraries to implement the grid layout for performance reasons and to avoid uneccessaryly cluttering the app. The styling is loosly based on code from http://www.responsivegridsystem.com/

- At this time a bug exists on the interactions branch that if the user votes on the last photo on the row, the layout of the row below gets disruputed.

## Testing
Using Rspec I've implemented 500px API related tests for the photo_showcase and interactions branch. The tests can be run on each branch using 'bundle exec rspec spec/fivehundredpx_api_spec.rb'. To view the tests I've created on each branch view the fivehundredpx_api on both branches.

### Some further implementations for the future:
Work on design, user experience, front end development, and implement an unvote button for each photo.

