# 

library has owners [1..n]
each device is mapped to one and only one library, for storing synced camera roll (photo).

library has corresponding descriptive information, such as phone model.


Create new library for device:

(1) Joe has HUA, logged in on mobile device, connected to NAS directly. create HDA, device binding

(2) Jane is admin but Joe isn't. Jane create a HDA for Joe's mobile phone (remotely?). 
probably best solution is to create HUA first.

Then what? and key/cert?
or deploy key/cert first, and reusing logic (1)
or create HUA first?

```
Create HDA

GET /libraries HTTP 1.1
Auth: HUA

POST /libraries
Auth: HUA
{
    type: 'device',
    name: string
    ....
}

return:
{
    UUID: xxxxx
}

Update photo to create
POST /libraries/xxxxxx-xxx-xxx


``````
permission:
{
   owner: [uuid], // (1..n)
   writelist: [uuid], // (0..n)
   readlist: [uuid], // (0..n)
}

Drive : (root folder has permission)

files, folders, hierarchical

Each files/folders can have permissions.

Library: (root folder has permission) 

Flat collection, files (no permission, inherits library's permission)

~~~~~~~~~~~~~~~~~~~~

Each user has one drive, 0 to n library

````
My Drive -------
          |
          ------

Share to me ----


My Libraries ----
````




















WSUser
{
	UserID;
	Name;
	HostDeviceSN;
	PortraitImageID;
	Email;
}
```