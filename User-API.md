* 用户

HDA has owners [1..n]
HDA has one and only one library, for storing synced camera roll (photo).

HDA has corresponding descriptive information, such as phone model.

1. Get All Users

2. Create new Host User Account (must be admin/priviledged)

Logged in as admin from web/electron.

3. Create new Host Device Account (HDA), (must be HUA)

(1) Joe has HUA, logged in on mobile device, connected to NAS directly. create HDA, device binding

(2) Jane is admin but Joe isn't. Jane create a HDA for Joe's mobile phone (remotely?). 
probably best solution is to create HUA first.

Then what? and key/cert?
or deploy key/cert first, and reusing logic (1)
or create HUA first?

```
GET /users HTTP 1.1 (May ?x=1&y=2...)
Header: Accept, application/json
Return:
{
    
}

status code: 200 success
             3xx bad parameter
             4xx ???
             500 internal error (client may retry or may not retry)

Create new HUA
POST /users
Header: Accept, application/json
Authorized (admin required)
{
    username: xxxx
    password: xxxx (plain text, don't) 
}

Return:
{
    UUID:
    username:
}

status code: 200
             500

```

Create HDA

```

GET /??? HTTP 1.1
Auth: HUA

POST /??? 
Auth: HUA
{
    username: string (optional)
    (optional)
}

return:
{
    UUID: xxxxx
}







WSUser
{
	UserID;
	Name;
	HostDeviceSN;
	PortraitImageID;
	Email;
}
```