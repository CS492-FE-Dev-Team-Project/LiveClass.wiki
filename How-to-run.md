## Dependencies
You should install [docker](https://docs.docker.com/get-docker/) and [docker-compose](https://docs.docker.com/compose/install/).

<br>

## Run Development Server

This repository contains both client and server implementation, each in separate folder.
There are two ways to start project :


1. Run server only, which hosts client (at localhost:5000)
    
    Run `yarn build:run` at [root directory](./) to build client & server, start server, and host client on the server at localhost:5000.  
    Run `yarn prebuild:server` to build only client and update the hosting.

<br>

2. Run two separately, each using different ports (localhost:3000, 5000) - for Client Development
    
    To run client,  `yarn start` at [client directory](./client/) to build client and start on its own.  
    This is often used to facilitate works on client-side only, as updates to client are reflected directly (by Webpack watch) without having to build it into hosting server. 

    To run server, `yarn up` at [server directory](./server/) to build server Docker image and start container.
    If you want to rebuild the container, run `docker-compose up --build`.
    Server will run with `nodemon`, watching modifications in [src](./server/src) directory. The server will be automatically re-run when files in [src](./server/src) are modified.




<br>


## Stop

Running `yarn clean` command at [root directory](./)  will stop the running containers and tear them down.