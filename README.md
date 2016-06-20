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
This branch displays the top 100 popular photos at a given time based on the number of times the photo has been viewed.

- I chose to sort the photos by the number of times each photo was viewed because I think this is the most accurate way to display the most popular photos. Whether or not the user decided to vote or favourite an image, the user still viewed the photo which demonstrates the popularity level.

- I decided on a grid layout for the images because I thought this was the best way to maximize screen space while making it more visually appealing to the user. I made this layout responsive so that the number of photos per row change with the width of the screen.

**interactions**:
This branch implements the same task of the photo_showcase branch with additional features. Users have the ability to sign into their 500px account with the help of OAuth and the 500px API. Once the user signs in successfully, the user has the ability to vote on photos as well as sign out of the platform.

- Once the access token is received, it is stored in a class variable located in fivehundredpx_api.rb, a custom class that I created. I chose this method because of security reasons. The access token generated represents a user that is logged in to 500px. The holder of this token can act on the user's behalf and can perform any action that the 500px API allows. This shows the importance of the access token. I considered storing this item as a cookie, a session, in local storage, or in a back end database however all of these methodologies have their own weaknesses which a malicious individual could take advantage of. With my method, the token is gone once the user closes the tab of the web page or if the token expires. The token is not being stored anywhere on the browser or in a database. The first couple of answers to this post provide some useful information to why I made my decision: http://security.stackexchange.com/questions/80727/best-place-to-store-authentication-tokens-client-side

**grid_setup:**
In this branch, I created a responsive grid layout for the photos. I merged this branch into both the photo_showcase and interactions branch to improve the design.

- I decided not to integrate any frameworks or libraries to implement the grid layout. This was done for performance reasons and to avoid unnecessarily cluttering the app. The styling is loosely based on code from http://www.responsivegridsystem.com/

- At this time, a bug exists on the interactions branch. If a signed in user votes on the last photo of a row, the layout of the row underneath gets disrupted.

## Testing
Using Rspec, I've implemented tests in the photo_showcase and interactions branches. These tests can be run on each branch using 'bundle exec rspec spec/fivehundredpx_api_spec.rb'. To view the tests that I've created, view the fivehundredpx_api_spec.rb file on each branch.

### Some further implementations for the future:
Work on design, user experience, front end development, and implement an unvote button for each photo.

