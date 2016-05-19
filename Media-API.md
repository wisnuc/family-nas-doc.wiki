Media API is designed to 

1) flatten permission. that is, user retrieve all media files, without concern on where files are stored.
2) media api provide in-file meta data. (may requires some work-around solution)

Volatile, Query Result

```
retrieve all meta data 
GET /media
{
    kind: 'image' or 'video'
    width:
    height:
    type : {jpg, gif, png, ...}
    exif ; {}
}

GET /media?filter='photo'

retrieve binary file
GET /media/[digest]?type=original


retrieve thumbnail
GET /media/[digest]?type=thumbs&width=xxx&height=xxx

maximum (4096)

```

This query get all comments user can view on this media.
```
GET /media/[digest]?type=comments

example results:
[
  {
    creator: UUID,
    dateTime: xxxx (TBD),
    text: STRING
  }
]
```