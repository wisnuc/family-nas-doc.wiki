something new and fantastic

# Concept

**User**

A human being, represented by a UUID

**Media**

A media file, photo or video, represented by Digest (SHA256)

**Share**

Share is defined with two sets: one photo set, and one user (viewer) set. besides, share has exactly one owner (creator) and an archive (bool) property

**Album**

Album is defined with three sets: one photo set, one viewer set, and one maintainer set, besides the owner and archive property.

**Media Comment**

Media Comment is a collection of comment, for a given media file.

# Authorization

In new design, permission is not a predefined data object any more. Instead, it is considered as the result of authorization.

Each time, a user creates a share, either by the action of sharing one or more media, or by creating an album which has viewers other than himself, he is authorizing two permissions:

* First, he is authorizing viewers in the share, having the permission to view these media; 
* Second, he is authorizing every viewer to view other viewers' comments on these media.

The first case can be defined in this way:

Supposing user **U** created a share **S**, with a media set {m<sub>1</sub>, m<sub>2</sub>, ...m<sub>x</sub>}, and a viewer set {v<sub>1</sub>, v<sub>2</sub>, ...v<sub>y</sub>};

Each atomic media-view authorization can be defined as:

auth = (m<sub>x</sub>, v<sub>y</sub>, S)

in which m is a media, v is viewer, and S is the share (and hence, the creator U)

Each share action will create a collection of atomic media-view authorization, if M set has x elements and V set has y elements. The number of resulted media-view authorization will be `x * y`.

Similarly, each atomic media-comment-view authorization can be defined as:

auth = f(m<sub>x</sub>, v<sub>y1</sub>, v<sub>y2</sub>, S)

Theoretically, this will resulted in a huge amount of atomic m-c-v authorization when a share or album is created, but in reality, the above two indices can be merged into one simple table.

# Authorization Index Table/Collection

```
{
  media: 'xxxx', # media file digest
  viewer: [], # viewer list, include creator; for album, include all viewer and maintainer, dedup
  creator: UUID, # creator uuid
  share: UUID, # share uuid
}
```

To determine if a user can view a medium, query the table to find if at least one record, whose viewer list contains the user. If yes, he can view it. If no, he cannot.

To determine if a user can view a certain users comment on a specific medium: 

1. query the table to find **ALL** record whose viewer list contains the user
2. merge all records' viewer list, dedup

The resulted list is the users whose comments on the given medium can be viewed by the user. Or vice versa, who can view this user's comments on this medium.

If a medium file has comments from a set of users, denoting this set as **C**, and above result as set **U**, then the final user set, whose comments on this medium file can be viewed by the user will be:

the union set of C and U.

# Media Comments API

Media Comments API can be simply extended on Media API. see Media API

# Media Share Document Format


```
# SHARE document in mongo
{
  UUID: xxxx  # Share UUID
  
  items: [
    ... # mongo _id / version
  ]
  
  latestKey: # _id of latest items

  album: bool
  sticky: bool
  archived: bool # archived bit of latest items
  tags: [STRING] 

  mtime: # mtime of latest items
}

# single version
{
   _id: mongo document id/key, used as version

   docVersion: xxxx

*  creator: UUID # creator's uuid
*  maintainers: [] # uuid list
*  viewers: [] # uuid list

*  album: bool # true or false, default false, for album true
   sticky: bool # reserved field, default false
   archived: bool # used for delete, default false
   tags: [] # string list, not used now, default empty   

*  contents: [ #
     {
*       creator: UUID,
*       type: 'media',
*       digest: xxxxx,
        ctime: # create time
     }
   ]
   
   mtime: # last modified time
}
```

Field with * must be provided when posting. _id, ctime and mtime are generated from server. Each time user post, the server replys:
```
{
  UUID: xxxx
  latest: {
    ...
  }
}
```

The share includes full doc.

# Get 

retrieve all media shares a user can view.
```
GET /mediashare

Reply
[
  {
    UUID: xxxx,
    latest: { # the latest version of share document
      ....
    },
  },
  {
    ...
  },
  ...  
]
```

query string: format (valid value: key)
```
Get /mediashare?format=key

reply:
[
  {
    UUID: xxxx,
    key: _id
  },
  ...
]
```

query string: after=[UTC_TIME]
```
GET /mediashare?after=[UTC_TIME]
GET /mediashare?format=key&after=[UTC_TIME]
reply a set of result with mtime after given UTC_TIME
```

get single share
```
GET /mediashare/UUID

reply
{
  document
}
```

get owner set
```
GET /mediashare/UUID # UUID = user UUID
reply
[
  'xxxxx',#  digest
  ...
]
```

# POST

create new
```
POST /mediashare
{
  ...
}

reply
{
  UUID:
  latest: {
    <document>
  }
}
```

update existing
```
POST /mediashare/UUID
{
  ...
}

reply:
{
  <document>
}
```








