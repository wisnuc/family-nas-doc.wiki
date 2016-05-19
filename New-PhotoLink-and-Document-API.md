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

These can be defined in this way:

Supposing user **U** created a share **S**, with a media set {<sub>1</sub>, m<sub>2</sub>, ...m<sub>n</sub>}, and viewer set {v<sub>1</sub>, v<sub>2</sub>, ...v<sub>n</sub>}







