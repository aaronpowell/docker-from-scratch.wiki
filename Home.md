Welcome to the exercises from my **Docker, `FROM scratch`** talk. You'll find each exercise is tagged in the git repository using `step-*` to step through, and each step is a progression on the last one. (Almost) All of the steps will use `run.bat` in the root of the git repo, so this is obviously intended to run on Windows (using Linux containers though), if you're on a non-Windows OS you'll need to pull the commands out of the `run.bat` file.

Here we'll explain each step and the intended run sheet from the talk.

## Step 1 - Hello World

_Goal_: Start a basic container from an `Ubuntu` image.

You'll be dropped into an interactive Ubuntu container running `/bin/bash`.

### Exercises

- Run `ls` to see what's on the file system
- Run `mkdir /foo` to make a new folder at the root of the container
- On the **Host** run `docker ps` and see the running container
- On the container run `exit` to stop the process and shutdown the container
- On the **Host** run `docker ps` and see the container isn't listed, add a `--all` flag to see the stopped container
- On the **Host** run `docker start <container id>` to start the container
- On the **Host** run `docker attach <container id>` to connect back into the container
- On the container run `ls /` and see that the `/foo` folder is still there

## Step 2 - Multiple containers from the same image

_Goal_: Start multiple containers that run in isolation of each other, and will remove themselves when stopped.

You'll start three containers, `ubuntu1`, `ubuntu2` and `ubuntu3`, all detached.

### Exercises

- Start three terminals and run `docker attach ubuntu1/2/3` in each to connect to each container
- Pick a container and run `mkdir /foo` on it
- On a different container run `ls`, the `/foo` directory won't exist
- On the **Host** run `docker stop ubuntu2`
- On the **Host** run `docker ps --all` and `ubuntu2` is no longer listed

## Step 3 - Volume mounting

_Goal_: Learn how to mount a volume into a running container

_Note_: If you're on a non-Windows OS you'll need to change `%CD%` to your OS's approach of getting the current working directory.

### Exercises

There are no explicit exercises here other than running the `docker run` command and observing the output.

## Step 4 - Single process containers

_Goal_: Run a single process in a container

### Exercises

_Note_: You're dropped into a [Node.js](https://nodejs.org) REPL, not `/bin/bash`.

- Run `console.log('Hello World');`
- Run `const fs = require('fs'); fs.readdir('/', (err, paths) => console.log(paths));` and see the file system info

## Step 5 - Run a node.js webserver

_Goal_: Run an application in a node.js container

_Note_: If you're on a non-Windows OS you'll need to change `%CD%` to your OS's approach of getting the current working directory.

### Exercises

- (After the container is started) On the **Host** run `curl http://localhost:3000` to get the response from the webserver
  - This will result in an error, that's expected
- On the **Host** run `docker inspect --format='{{range $p, $conf := .NetworkSettings.Ports}} {{$p}} -> {{(index $conf 0).HostPort}} {{end}}' node`
  - No port bindings are listed

## Step 6 - Run a node.js webserver with port binding

_Goal_: See how we can use port bindings from host to container.

_Note_: If you're on a non-Windows OS you'll need to change `%CD%` to your OS's approach of getting the current working directory.

### Exercises

- (After the container is started) On the **Host** run `curl http://localhost:8080` to get the response from the webserver
- On the **Host** run `docker inspect --format='{{range $p, $conf := .NetworkSettings.Ports}} {{$p}} -> {{(index $conf 0).HostPort}} {{end}}' node`
  - See that the port `3000` on `tcp` in the container is bound to `8080` on the host

## Step 7 - Creating images

_Goal_: Introduce the `Dockerfile` and create an image.

### Exercises

- Open the `Dockerfile` in an editor
  - Inspect the different commands in the Dockerfile, see [the reference](https://docs.docker.com/engine/reference/builder) to understand them
- On the **Host** run `docker images`
  - There is a new image called `nodejs-app` which we just created
- On the **Host** run `docker ps` and see the `node` container uses the `nodejs-app` image

## Step 8 - Intro to `docker-compose`

_Goal_: Introduce `docker-compose` for defining environments.
