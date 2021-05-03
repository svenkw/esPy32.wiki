### Quick start
This page explains how to quickly set up an esPy32 server. It also gives an overview of the possible configuration options and default values.

### Getting started
If you want to use the esPy32 server without having to look at the Python code, it is enough to simply run the `quickstart.py` file. This file takes care of everything (as long as all the necessary python packages are installed). 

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