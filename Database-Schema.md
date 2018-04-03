# Database Schema

## Users
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`username`|String|Not Null, Indexed, Unique|
|`password_digest`|String|Not Null|
|`session_token`|String|Not Null, Indexed, Unique|
|`email`|String|Not Null, Indexed, Unique|
|`profile_picture_url`|String||
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
* Destroying a user will remove all blogs, likes, and follows associated with that user
<Enter>

## Blogs
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`author_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`content_type`|String|Not Null, Options(text, quote, image, audio, video)|
|`title`|String||
|`description`|Text||
|`quote`|String||
|`image_url`|String||
|`gif_url`|String||
|`audio_url`|String||
|`video_url`|String||
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
* Inputs are dependent on `content_type` (i.e., Image type cannot upload an audio url)
* Validations are also dependent on `content_type` (i.e., Image content type cannot have an empty image url)
* Destroying a blog will remove all likes associated with that blog
<Enter>

## Follows 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`follower_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`followee_id`|Integer|Not Null, Foreign Key(refers to a user), Indexed|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

## Likes
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`liker_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`liked_blog_id`|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

# **Bonus**
<Enter>

## Hashtags
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`tag`|String|Not Null|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

## Hashtaggings 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`tag_id`|Integer|Not Null, Foreign Key(refers to Hashtag), Indexed|
|`blog_id`|Integer|Not Null, Foriegn Key(refres to Blog), Indexed|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

## Shares 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`sharer_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`shared_blog_id`|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

## Messages
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`receiver_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`sender_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`subject`|String|Not Null|
|`message`|Text|Not Null|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

## Notes
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`user_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`note_type`|String|Not Null, Options(reblogged, liked)|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

## Reblogs 
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`reblogger_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`blog_id`|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

