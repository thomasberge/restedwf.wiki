There are any components that make up the Rested Web Framework, but some are more central. They include:
- RestedRequestHandler
- RestedRequest
- RestedResponse
- RestedResource

The RestedRequestHandler acts as the main loop of the server application. Its job is to receive requests, transform the requests and pass them to the correct resource.