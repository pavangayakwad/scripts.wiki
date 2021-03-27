1. Navigate to server installation path : `C:\Program Files\MongoDB\Server\4.4\bin`
2. Open `mongod.cfg` file

# Expose MongoDB to outside world

Change this 

```
net:
  port: 27017
  bindIp: 127.0.0.1
```

to

```
net:
  port: 27017
  bindIp: 0.0.0.0
```

_You may also consider changing the **default port** to something else because hackers are very active at stealing MongoDB data as it contains most of the business critical information._

# Enable Security In Mongo DB

set the following setting in cfg file:

```
security:
  authorization: "enabled"
```

**You must restart the mongodb service for configuration changes to take effect**


# Create Root user who can access and manage all collections

1. Navigate to server installation path : `C:\Program Files\MongoDB\Server\4.4\bin` and open it in cmd.exe, run "mongo" exe.
2. Connect to mongo db server from console using the connection string as follows: 
`mongo "mongodb://username:password@localhost:27017"` or without credentials `mongo "mongodb://localhost:27017"`

Then change to `admin` db.

`use admin`

then run the following command to create `root` user
 
```
db.createUser(
  {
    user: "myroot",
    pwd: "****",
    roles: [ { role: "root", db: "admin" }]
  }
)
```