Atlas has been designed to allow users to easily create their own modules that respond to and interact with the rest of the Atlas system; this is achieved by using a many-to-many messaging system to communicate between Atlas components. Whenever an internal Atlas components performs a specific task (opening the dome, starting a new observation, changing the filter), the component sends a message to a message broker that redistributes that message to whoever wants to receive it. 

By listening to these messages, and sending some of your own in response, your module can react with the rest of the Atlas system. The standard that defines these messages can be found [here](https://github.com/yerkesobservatory/atlas/wiki/Messaging-Standard). The Atlas library also provides access to various modules and routines to make working with the observatory easier, as well as accessing the observation database. 

To make the implementation of custom/new modules easier, a base template is provided in [modules/templates/base.py](https://github.com/yerkesobservatory/atlas/blob/master/modules/template/server.py). We strongly recommend opening that file and giving it a quick read before you continue... 

...

Now that you're back. This file serves as template for you to fill in your desired functionality; indeed, many internal Atlas components are only slight modifications to this template. 

#### Creating a module
To create a module, create a directory with the name of your module in `/modules/`. To demonstrate this process, we are going to go through the process of creating a simple server, called `LoggingServer`. The goal of this server is to log every message that it receives to a file. To create the module, we create a directory in `modules`

    mkdir modules/logging

and create a `__init__.py`, and copy our template over

    cd modules/logging
    cp ../templates/server.py .
    touch __init__.py

We then edit `server.py` to change the name of our module to LoggingServer

    # change 
    class MyServer(base.MQTTServer):

    # TO
    class LoggingServer(base.MQTTServer):

Finally, edit `__init__.py` to create a reference to a `Server` object. 

    ## add this to __init__.py
    from . import server
    Server = server.LoggingServer

Once you have done this, the normal Atlas startup script `atlas` will recognize your module and it can be started like any other Atlas module

    # note, we use the name of the directory we created, 'logging', not 'LoggingServer'
    ./atlas start logging 

Ta Da! You should now have an Atlas module that does absolutely nothing. We will change that in the next section. 

#### Reacting to messages
Whenever your module receives a message on one of its subscribed topics, the `process_message` function is called. 

    def process_message(self, topic: str, msg: {str}):
         # for you to fill in

As indicated in the function definition, `topic` will be a string containing the topic that that message arrived on (`/seo/pipeline`, `/seo/queue`), and `msg` will be the Python dictionary (_not_ JSON) that was sent by the sender. A common method of parsing these messages is below:

    def process_message(self, topic: str, msg: {str}):
    
         if msg.get('type') == 'enable':
                self.custom_enable_func() # or some other function that implements your behaviour


#### Sending messages to the rest of the infrastructure
To send messages to the rest of the SEO infrastructure, use the `publish` function. The SEO infrastructure is built around JSON messages which are string representations of Python dictionaries. Therefore, any message you wish to send should be a Python dictionary with string keys. 

For example, to publish a message to the topic `/seo/queue`, we do

    msg = {'type':'hello world!'}
    self.publish('/seo/queue', msg)

and voila! Your message will be sent to all modules listening on the `/seo/queue` topic. 

#### Printing and logging
Any statements that you wish to print, and that are important to your module, should be printed using the `log()` function. This function prints your message to the screen in a format consistent with other SEO modules (in color too!) and also writes the message to a log file in a standard SEO log directory; this makes debugging your module easy for us system admins! 

    self.log('This is my uber important log message')    # this defaults to white

    self.log('This is a warning', color='magenta')      # magenta - not quite red, but still bad

    self.log('Fatal error. Quitting', color='red')

Valid colors are `red`, `green`, `blue`, `cyan`, `white`, `yellow`, and `magenta`. 

#### Sending E-Mail
If you wish to send an email to yourself, or someone else, from within your code, just use the `email()` method. This is sent asynchronously by the SEO notification server so your code will return immediately and let you get back to doing cool things. 

    self.email("This is the message that I want to send!", "myfancyemail@email.com")

#### Closing up
If you open any files, connect to do any services, or do anything that requires some cleanup work whenever the module is going to quit (or be terminated), put it in the `close()` function definition in the template; this function will always be called right before the module is shutdown. 

 

    