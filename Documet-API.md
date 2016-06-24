# Discarded @Jun 03 2016

Document is designed to be:

1. holder of a collection of lower layer content, such as media, or file.
2. full permission
3. commentable (for convenience, may be changed in future)


Each item in content has full information for retrieving the file.

On behalf of the creator.


Permission:

1. Entry Permission.
2. Filter Permission. (overlay another permission on specific item)
3. Veto Permission (verify entry User). User may apply a veto permission on lower layer content.

````
photolink: 

permission: ['public'] // uuid validator validate a string: if it is uuid, it is user, if not, it is a group name. all uuid and group name must be validated when creating document.
doctype: 'photolink',
version: '1.0'
content: { // immutable
  creator: uuid (must be the same creator with the document)
  kind: must be 'media'
  digest: xxx (!!!!when creating document, the creator must have the privilege to access this media)
}

nobody can add content
nobody can delete content
everybody pass permission test may patch comment.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~

album
creator: document creator UUID
doctype: 'album'
version: '1.0'
content: [ // 0..n
  {
    creator: xxx
    kind: 'media'
    digest: xxx, // validation
  }...
]

permission: {
  writelist: ['public', xxxx-xxx-xxx-xxxx],
  readlist: [xxxx]
}

1. read: every body pass readlist test can retrieve this document
2. add content: everybody pass writelist, and creator test can add content to album
3. delete content: everybody pass writelist test can remove his/her own content, document creator can delete all content.
4. comment: everybody in readlist can comment

{
    uuid,      // UUID ( server generate ) ?
    digest,    // SHA-256 for version control ( server generate ) ?
    creator,     // UUID ( server generate )

    doctype: string ('photolink', 'album')
    version: string (doctype version) 
    contents : [
      {
        creator: uuid (user)
        kind: 'media' or ... (low level api domain)
        digest: (for media) (unique identifier)
      },
      {
       ...
      },
      ...
    ],
    comments: [ ] // see comment definition blow

    createTime : server generated
    lastModifiedTime: server generated
}