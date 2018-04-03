# Database Schema
`monkey`
## Users
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Username|String|Not Null, Indexed, Unique|
|Password Digest|String|Not Null|
|Session Token|String|Not Null, Indexed, Unique|
|Email|String|Not Null, Indexed, Unique|
|Profile Picture Url|String||
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
* Destroying a user will remove all blogs, likes, and follows associated with that user
<Enter>

## Blogs
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Author ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Content Type|String|Not Null, Options(text, quote, image, audio, video)|
|Title|String||
|Description|Text||
|Quote|String||
|Image Url|String||
|Gif Url|String||
|Audio Url|String||
|Video Url|String||
|Likes|Integer||
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
* Inputs are dependent on type of blog post (i.e., Image type cannot upload an audio url)
* Validations are also dependent on type (i.e., Image content type cannot have an empty image url)
* Destroying a blog will remove all likes associated with that blog
<Enter>

## Follows 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Follower ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Followee ID|Integer|Not Null, Foreign Key(refers to a user), Indexed|
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
<Enter>

## Likes
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Liker ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Liked Blog ID|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
<Enter>

# **Bonus**
<Enter>

## Hashtags
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Tag|String|Not Null|
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
<Enter>

## Hashtaggings 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Tag ID|Integer|Not Null, Foreign Key(refers to Hashtag), Indexed|
|Blog ID|Integer|Not Null, Foriegn Key(refres to Blog), Indexed|
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
<Enter>

## Shares 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Sharer ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Shared Blog ID|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
<Enter>

## Messages
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Receiver ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Sender ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Subject|String|Not Null|
|Message|Text|Not Null|
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
<Enter>

## Notes
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|User ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Note Type|String|Not Null, Options(reblogged, liked)|
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
<Enter>

## Reblogs 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|Reblogger ID|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|Blog ID|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|
|Created At|Date Time|Not Null|
|Updated At|Date Time|Not Null|
<Enter>

