# checkdmarc-web-docker

The docker version of the checkdmarc web

## Why create a web version of checkdmarc?

Websites and much easier to use and understand for some people. Plus, it promotes the `checkdmarc` and `parsedmarc` projects.

## How to use this repository

- Generate your api using the python generate_api_key.py command inside the checkdmarc-web-backend directory (note it down)
- Edit the .env file inside the checkdmarc-web-frontend and checkdmarc-web-backend folder
- Build the frontend image using docker build . -t checkdmarc-web-backend (inside the backend directory)
- Build the backend image using docker build . -t checkdmarc-web-frontend (inside the frontend directory)
- Fire up the stack using something like docker compose up and go to the URL you specified in the .env file
