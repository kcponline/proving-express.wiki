Welcome to the proving-express wiki!

The purpose of this repo is to demonstrate that with little knowledge of nodejs and javascript, a person can still use express server and dive right into the world of open source development.

I. Prerequisites (things that won't be covered or shown):

1. nodejs installed: https://nodejs.org/en/
2. git bash for windows and terminal for mac
3. github set up

II. Abstract: 

This demo uses a minimal sample to show the anatomy of the express server codes and progressively or incrementally add complexity for multiple server, routing, request, and POST per each branch.  Although, the beginning part of this demo is mostly on creating github repo.

III. Demonstration:

Create a github repo to keep track of feature introduction with version control and ability to share the work in progress for feedback with peers or mentors.

1. Create a repo named proving-01-express on github.
1. Create a local directory (on computer) named proving or proving-ground and change directory (cd) into it.
1. Clone the proving-01-express repo.
1. Create a server.js in the repo and type up the code exactly as shown on the sample.js or as shown below and save.

`var http = require('http');`

`var PORT=8080;`

`function handleRequest(request, response){
    response.end('It Works!! Path Hit: ' + request.url);
}`

`var server = http.createServer(handleRequest);`

`server.listen(PORT, function(){
    console.log("Server listening on: http://localhost:%s", PORT);
});`

1. Commit and push to repo.
1. Create package.json with `npm init` in the repo.
1. Start the express server with `node server.js`.
1. End the express server with `ctrl c`.

IV. Summary

1. The anatomy of a minimal express server consists of the following main sets of codes:
1. require/import the HTTP module for creating the server.
1. define a port for the single instance of server to run on.
1. define a function which handles requests and sends response.
1. create by defining a server with HTTP module, its createServer method to embed handleRequest function.
1. start the server and console.log a string and PORT number to signify that a server is running.
