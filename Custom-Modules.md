To make the implementation of custom/new modules easier, a base template is provided in [templates/server.py](https://github.com/yerkesobservatory/seo/blob/master/templates/server.py). We strongly recommend opening that file and giving it a quick read before you continue... 

This file can be copied into the `modules/` directory and modified to implement whatever functionality is desired. This document outlines some of the features of this template (inherited from its [parent](https://github.com/yerkesobservatory/seo/blob/master/templates/mqtt.py)). The template is documented so it should be fairly straightforward but a few methods and members are not described in the code. 

The template handles the connection and disconnection with the MQTT broker, as well as providing a number of convenient functions to help build interesting modules. 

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

 

    