## Introduction

garticband is a real-time multiplayer music production game run in the browser.

The front-end is a Sveltekit app and the backend is a Node.js server that uses Sockets.io to manage game state and propagate changes in real time.  

## Installation and Running

To run this app, you will need to run the frontend and backend servers simultaneously. The frontend server serves the static HTML, CSS, and JavaScript files (generated when the app is built), while the backend server manages game state (tells users when turns start, which players are in the room, what those players' moves are, etc). 

Before running the project, you will need to install [Node.js](https://nodejs.org/en).


### Frontend

From the root directory of the project, navigate to `frontend/garticband`. This directory houses the Sveltekit app for the frontend.

```shell
cd frontend/garticband
```

Install the project's dependencies.

```shell
npm install
```

Create a file called `.env` in `frontend/garticband`. Inside the file, specify the backend url. For example:

```config
PUBLIC_SERVER_URL="http://localhost:3000"
```

Finally, run the frontend. Note the url of the server that spawns.

```shell
npm run dev
```

### Backend

Navigate to the backend directory from the root of the project.  

```shell
cd backend
```

Next install this project's dependencies.

```shell
npm install
```

Finally, create a `.env` file in the `garticband/backend`. Here you can specify project-specific details like turn duration, max players in a room, etc. For example,

```config
PORT=3000
FRONTEND_URL="http://localhost:5173"

# Configure Project-specific details
TURN_DURATION_SECS=3
PREVIEW_DURATION=3
NUM_TIMESTEPS=32
PLAYERS_IN_ROOM=4
```

`PORT` and `FRONTEND_URL` are mandatory. Use the frontend url you noted earlier.

## Usage

First, a player must create a room. Other players should join the created room by navigating to the same url or entering the room ID manually.

Once enough players have joined, players will be able to ready up, and once every player is ready, the game can start.

First, every player selects a different instrument. Once that is complete, composition can begin.

Each player takes turns using the composer to create a short musical composition using with instrument. The composer consists of a sequencer (the matrix of selectable boxes that takes of most of the screen) and samples corresponding to each row. When a box is selected, that signifies that the sample on that boxes' row should play when the ticker (denoted by white outlines around the boxes) hovers over the row the box is on.

Once all players have finished their compositions, every player will be able to hear their individual pieces combined together with their teammates.

And that's it! We hope to add more gamemmodes, instruments, and the ability to manually adjust volume levels for your instruments in the future!