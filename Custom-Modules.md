Atlas has been designed to allow users to easily create their own modules that respond to and interact with the rest of the Atlas system; this is achieved by using a many-to-many messaging system to communicate between Atlas components. Whenever an internal Atlas components performs a specific task (opening the dome, starting a new observation, changing the filter), the component sends a message to a message broker that redistributes that message to whoever wants to receive it.

By listening to these messages, and sending some of your own in response, your module can react with the rest of the Atlas system. The standard that defines these messages can be found [here](https://github.com/yerkesobservatory/atlas/wiki/Messaging-Standard). The Atlas library also provides access to various modules and routines to make working with the observatory easier, as well as accessing the observation database.

To make the implementation of custom/new modules easier, a base template is provided in [modules/templates/base.py](https://github.com/yerkesobservatory/atlas/blob/master/modules/template/server.py). We strongly recommend opening that file and giving it a quick read before you continue...

...

Now that you're back. This file serves as template for you to fill in your desired functionality; indeed, many internal Atlas components are only slight modifications to this template. Note: Atlas is developed using Python 3.6; it is unlikely that any version of Python < 3.5 will work, and Python 2.* version will not work. Please run `python --version` to ensure that you have a compatible Python version.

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

As indicated in the function definition, `topic` will be a string containing the topic that that message arrived on (i.e. `/atlas/pipeline`, `/atlas/queue`), and `msg` will be the Python dictionary (_not_ JSON) that was sent by the sender. A common method of parsing these messages is below:

    def process_message(self, topic: str, msg: Dict[str, str]):

         if msg.get('type') == 'enable':
                self.custom_enable_func() # or some other function that implements your behaviour

To continue our example of writing a logging server, we will write a process message function that takes all messages on a topic and writes it to a filename with the name of that topic.

    def process_message(self, topic: str, msg: Dict[str, str]):


         # get last word in topic - i.e. '/atlas/queue' -> /queue'
	 fname: str = topic.split('/')[-1]

         # open the file for that topic
	 with f as open(fname, 'a'):

             # and write the message to the file
	     f.write(msg)

... and we are done. Run the LoggingServer with `./atlas start logging` and your module will start saving all Atlas messages to files. If all you wish to do is react to events in the observatory, then you can stop reading here. If you wish to send messages to other components, then continue reading.

#### Sending messages to the rest of the infrastructure
To send messages to the rest of an Atlas infrastructure, use the `publish` function provided by `base.py`. The Atlas infrastructure is built around JSON messages which are string representations of Python dictionaries. Therefore, any message you wish to send should be a Python dictionary with string keys.

For example, to publish a message to the topic `/atlas/queue`, we do

    msg = {'type':'hello world!'}
    self.publish('/atlas/queue', msg)

anywhere in our module, and voila! Your message will be sent to all modules listening on the `/atlas/queue` topic.

#### Printing and logging
Any statements that you wish to print, and that are important to your module, should be printed using the `self.log` functions. This function prints your message to the screen in a format consistent with other Atlas modules (in color too!) and also writes the message to a log file in a standard Atlas log directory; this makes debugging your module easy for your system admins!

    self.log.info('This is for general purpose notifications!')

    self.log.warning('This is for stuff that's worrisome; but not fatal')

    self.log.error('This should only be printed for FATAL errors')

    self.log.debug('This can be used for detailed printing of technical messages')


#### Notifications
If you wish to send an email to yourself, or someone else, from within your code, just use the `email()` method. This is sent asynchronously by the Atlas notification server so your code will return immediately and let you get back to doing cool things. It is important to note that this method will always return True and will only work successfully if your system administrator has enabled and setup email notifications.

    self.email("This is the message that I want to send!", "myfancyemail@email.com")

Similarly, if you wish to post a message to Slack, use the `slack` method.

    self.slack('This is my slack message', '#queue') # sends to the 'queue' channel
    self.slack('This is my slack message', '@bob') # sends a direct message to the user 'bob'

This will only work if your administrator has enabled and setup the Atlas-provided Slack module.

#### Closing up
If you open any files, connect to do any services, or do anything that requires some cleanup work whenever the module is going to quit (or be terminated), put it in the `close()` method definition in the template; the Python interpreter attempts to call this function before your module is garbage-collected although there are rare cses when this might not get called.

Continuing our LogginServer example, we wish to print a bye-bye message when the server quits. To do this, we fill out the `close` method.

    self.close() -> bool:
        # We try our best to call this function at garbage-collection
        self.log.info('Bye-bye from the LoggingServer')