### Quick start and overview
This page explains how to quickly set up an esPy32 server. It also gives an overview of the possible configuration options and default values.

### Getting started
If you want to use the esPy32 server without having to look at the Python code, it is enough to simply run the `quickstart.py` file. This file takes care of everything (as long as all the necessary python packages are installed). 

### Getting data
The server can provide you with either image streams, or single images. The URLs for this are 

`[SERVER IP]/stream?cam=[CAM NAME]`

and 

`[SERVER IP]/capture?cam=[CAM NAME]`.

The first will send an mjpeg stream to the client, the second will send a single jpeg image. 

Finally, by connecting using `[SERVER IP]/shutdown/imadmin`, you shut down the server. "imadmin" is the default password. It can be changed in the config files (see below).

#### But what can I change?
The `quickstart.py` file simply contains the following code:
```
import esPy32

server = esPy32.Server()
server.run()
```

Here, the esPy32 package is imported, and a Server object is created. Then, the `run` method is called. That's all! That's all that is necessary to start a server. 

The configuration files of the server are typically located in a folder called `config` (original, I know) in the package. The ip address, port, server description, and all cameras can be configured in the files contained in this folder. If you want to store these files in a different folder, you can tell the server to look elsewhere using

```
server = esPy32.Server(config_folder = "Path to your folder")
```

Just make sure this is an absolute path. Similarly, the server can use html files to display error pages. These are located in the `static` folder. The location the server uses for this folder can be set using 

```
server = esPy32.Server(static_folder = "Path to your folder")
```

Of course, both the config and static folder can be set to custom locations at the same time. 

### Config files
As said above, the server is configured using two config files in a specific folder. These files are `server.json` and `cameras.json`. 


***
#### `server.json`
The server config file contains three parameters: the server ip address, the server listening port, and a description. These are really self explanatory. The description is not used in the code, but can be used if managing multiple esPy32 servers on a single machine (although I don't know why you would want that). Below is an example of what the `server.json` could look like.
```
{    
    "ip" : "localhost",
    "port" : 6969, 
    "description" : "Main server for managing stream connections to ESP32 CAM modules"
}
```

***
#### `cameras.json`
The cameras config file defines the cameras that are managed by the esPy32 server. The file contains a schema for each camera. A `cameras.json` file for two cameras should look something like the code below:

```
{
    "camera1" : {
        "ip" : "1.2.3.4",
        "stream_port" : 81,
        "location" : "Garden",
        "description" : "Camera located in the garden to look at birds when not at home. "
    },
    "camera2" : {
        "ip" : "5.6.7.8",
        "stream_port" : 81,
        "location" : "Bathroom",
        "description" : "This is a joke. Please do not use this server to put cameras in bathrooms (unless all parties are into that sort of thing)."
    }
}
```

The name of the schema defines how the camera can be reached. For example, the first camera stream can be accessed with the URL `[SERVER IP]/stream?cam=camera1`. The `ip` and `stream_port` field tell the server where to connect to the ESP32 CAM module. Note that this is different from the esPy32 server ip. The `location` and `description` fields are not used in the server code, but can for example be used to set up a webpage where you can easily switch between cameras with added descriptions.