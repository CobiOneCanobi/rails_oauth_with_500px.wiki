
A web application that grabs the 100 most popular photos based on times viewed from the 500px public API, uses 500px’s OAuth login, and supports user-specific social actions.

The web app allows users to log into the application using their existing 500px credentials. The web app will work as a standard OAuth client and obtain an access token from 500px.com.

Once a valid token is obtained, the user can execute user-specific actions on 500px resources. In this app, a user is able to vote on a photo from the list of the 100 most popular photos that are displayed.

RSpec is used to increase the reliability of the application by adding test coverage.