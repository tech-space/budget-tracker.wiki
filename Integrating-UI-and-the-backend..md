Currently, UI is being served as a container which has no coupling with the backend logic. We have to find a better way to give them interactions in an efficient way possible.

Hosting has to be in AWS.

Rough thought around the interaction would be something like this:

1. UI - 1 container
2. Backend - 1 container

3. Hosting - Parent container

Nginx from the parent container has to route to the respective containers based on the call.

