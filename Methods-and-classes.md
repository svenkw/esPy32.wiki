### Methods and classes
This page contains more detailed information about the underlying classes in the esPy32 package. It also explains the basic workings of the server, so that you can add your own handlers more easily.

***
#### Server
This is the main class of the package. As mentioned in the [quickstart guide](https://github.com/svenkw/esPy32/wiki/Quick-start), in order to run the server, an object of this class should be made. Then its main method, `run()`, should be called. After this, the server should be fully operational.

The server class contains several other methods, called _handlers_. These are the methods that are called when te server has to execute certain tasks, like sending an image or a 404 page. Custom handlers should be added as new methods to the Server class. 

###### Operation
When the `Server.run()` method is called, the server goes through several stages:
- The server listens for a short moment for incoming connections. When it detects one, the client handler is called (more about that below). A try-except block catches the timeout error when no connection is found, and sends the server into its next phase.
- For every initialised camera, the server checks if there are clients receiving a stream from this camera. If the camera is not yet streaming, but there are clients waiting, the camera object (see below) requests a stream from the ESP32 CAM module it represents. 
- For every initialised camera, the server checks if any of them is active, while no clients are listening. If so, the stream is shut down. 
- Finally, the server gets rid of any client stream threads that are no longer active. This ensures that cameras are disconnected when they are not needed. 

After the last step, the server goes back to listening again. 

##### client_handler
For every incoming connection, a method called `client_handler()` is dispatched in a thread. This client handler decides which more specialised handler should be dispatched, and sends the appropriate error message when there is a problem. It extracts the 'command' from the URL and saves it in `url_parsed[2`. Any queries are stored in `url_parsed[4]`. Then it simply checks if the extracted command is any of the predefined commands, and dispatches the correct handler. If the command is undefined, it sends a 404 page. Adding a custom handler can be done by simple adding a new if-statement before the final `else`. 
***
#### Camera
The Camera class is used to create objects that represent the ESP32 CAM modules. The server 'connects' to these objects, instead of directly to the actual modules. Each Camera object has its own image buffer and collection of _stream clients_. The stream clients are the threads of the clients receiving the image stream. The server can detect when a camera has no stream clients, and shut down the connection to the ESP module. 

The main method of the Camera class is `request_stream()`. This method connects the esPy32 server to the ESP32 CAM module, and requests a video stream. It updates the image buffer until the stream connection is shut down by the server. 

Camera objects are created automatically by the server when the Server object is created. The information for this is saved in the `cameras.json config file. More about this can be found on the quick start and overview page. 