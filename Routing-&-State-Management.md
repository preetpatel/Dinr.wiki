### Routing
To set up the routing in the application, React Navigation was used. You can learn more about it [here](https://reactnavigation.org/). Custom hooks and functions were made to make routing simpler. To add a new screen into the route, the screen must be added to the AuthSwitchNavigator and to the routes file.

### State Management
As this app is stateless, state management such as Redux or React's context API was not needed. The server maintains the session information and discards it after the session is complete.