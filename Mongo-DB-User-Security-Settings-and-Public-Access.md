1. Navigate to server installation path : `C:\Program Files\MongoDB\Server\4.4\bin`
2. Open `mongod.cfg` file

# Expose MongoDB to outside world

Change this 

`net:
  port: 27017
  bindIp: 127.0.0.1`

to

`net:
  port: 27017
  bindIp: 0.0.0.0`

_You may also consider changing the **default port** to something else because hackers are very active at stealing MongoDB data as it contains most of the business critical information._

# Enable Security In Mongo DB

set the following setting in cfg file:

`security:`
  `authorization: "enabled"`

**You must restart the mongodb service for configuration changes to take effect**