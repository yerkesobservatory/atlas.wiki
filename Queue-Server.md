## Queue Server

The queue server is responsible for receiving imaging requests for the queue, scheduling these into an optimal execution order, and manually executing the queue through the regular telescope control interface.

### Communication with the Queue Server
The queue server is subscribed to the `/seo/queue` topic of the MQTT broker; any messages published to this topic will be processed by the Queue Server. As with the entire SEO system, the Queue Server expects the contents of every message to be valid JSON; binary data can be contained as a field within a JSON blob. The currently recognized message syntax's are below: 

#### Adding a request
Any request with `'type': 'request'` in the JSON message will be interpreted as a request for a new session to be added to the queue. The other valid fields of a `request` message are:

`'targets'`: A valid string identifier of a target in a recognized catalog (i.e. 'm31', 'ngc6946' etc.). RA/Dec values will be added in a future release. This field is required; receiving a request without this field will result in the request being ignored. 

`'exposure_time'`: An integer, representing the time, in seconds, for each exposure. (default=60) 

`'exposure_count'`: An integer; for every filter, the queue will take `exposure_count` frames, each lasting `exposure_time` in seconds. It will also take this many dark frames, and twice as many bias frames. (default=1)

`'filters'`: An array of strings representing each filter to be used in the imaging session i.e `['clear', 'r', 'i']`. The Queue Server will take `exposure_count` frames, with length `exposure_time` *for each filter*. 

`'binning'`: An integer that will be interpreted as the desired binning for every frame in this imaging session (default=1)

`'user'`: A string identifying the user who requested the observation; this will be used for file naming as well as email notification when the session is complete. 
