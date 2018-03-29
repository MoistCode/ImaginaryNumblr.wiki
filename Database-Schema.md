# Database Schema

## Users
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Username|String|Not Null, Indexed, Unique|
|Password Digest|String|Not Null|
|Session Token|String|Not Null, Indexed, Unique|

## Blogs
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Author ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Type|String|Not Null, Options(text, photo, quote, link, audio, video)|
|Body|Text||

## Follows 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Follower ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Followee ID|Integer|Not Null, Foreign Key(refers to a user), Indexed|

## Likes
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Liker ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Liked Blog ID|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|

# **Bonus**

## Hashtags
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Tag|String|Not Null|

## Hashtaggings 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Tag ID|Integer|Not Null, Foreign Key(refers to Hashtag), Indexed|
|Blog ID|Integer|Not Null, Foriegn Key(refres to Blog), Indexed|

## Shares 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Sharer ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Shared Blog ID|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|

## Messages
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Receiver ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Sender ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Subject|String|Not Null|
|Message|Text|Not Null|

## Notes
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|User ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Note Type|String|Not Null, Options(reblogged, liked)|

## Reblogs 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Reblogger ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Blog ID|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|

