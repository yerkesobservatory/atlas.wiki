To allow remote control of a telescope (or telescopes) using a variety of methods, Atlas provides a websocket-based multi-user telescope server (TServer) that allows for access-control, advanced usage, and access to the various routines and utilities implemented in the core Atlas system. Since every major production programming language has a websockets library, it becomes trivial to control an Atlas telescope using your own code. If so, you must adhere strictly to the defined JSON-based messaging protocol defined below.

### Connecting
Atlas should never be using an insecure websocket connection (i.e. 'ws://') as it will allow an attacker to easily impersonate users and gain access to the telescope. We strongly recommend setting up Atlas with an 'wss://' address using Nginx (or another webserver) as a proxy.

The first message recieved by the TServer must include at least the three fields below (any additional fields will be ignored).

    {'action': 'connect', 'email': EMAIL, 'password': PASSWORD}

where EMAIL is the email address that the user is registered with in the Atlas system, and password is the hashed password, hased using the process below.

The users plain-text password must be encoded in UTF-8. The UTF-8 string must then be hashed using the SHA-256 hash algorithm (every major programming language will provide a function or library to do this for you). The hexdigest of this hash is then send in the 'password' field of the above connection message.

The TServer will verify the username and password with the database.

If the username and password is valid, and the telescope is not in use, it will respond with

    {"connected": True, result: "CONNECTED"}

If the username and password is valid, but the telescope is in use, it will respond with

    {"connected": False, result: "TELESCOPE IN USE"}

If the username and password is not valid, it will respond with either

    {"connected": False, result: "INVALID PASSWORD"}
    # or
    {"connected": False, result: "USERNAME NOT FOUND"}

If `connected == True`, then you are successfully connected to the telescope.

### Controlling the telescope

Once you are successfully connected, (you have received a message with "connected" == True), you can issue commands to the telescope via additional messages containing a 'command' key; additional keys in the JSON messages are provided as kwargs to the telescope functions. For example, to open up the telescope, the TServer requires the message

    {"command": "open_dome"}

If executing the command is successful, the TServer will respond with

    {"command": COMMNAD, "success": True, "result": RESULT}

where COMMAND is the requested command, and RESULT is the result of executing that command (this varies depending upon the command - can be a boolean in the case of "open", a dictionary in the case of "get_weather", or a string in the case of "current_filter").

If the TServer could not successfully execute your command, it will respond with either

    {"command": COMMAND, "success": False, result="NOT AUTHORIZED"}

if your user account is not authorized to run this command, or

    {"command": COMMAND, "success": False, result="COMMAND NOT FOUND"}

if the command is not a valid command for this telescope.
