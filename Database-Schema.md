# Database Schema

## User  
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
* Destroying a user will remove all blogs and follows associated with that user
  * Will transitively remove all likes associated with blogs as well
<Enter>

## BlogPost  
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

## Follow  
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`follower_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`followee_id`|Integer|Not Null, Foreign Key(refers to a user), Indexed|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

## Like  
|Column Name|Data Type|Details|
|-----------|---------|-------|
|ID|Integer|Not Null, Primary Key|
|`liker_id`|Integer|Not Null, Foreign Key(refers to a User), Indexed|
|`liked_blog_id`|Integer|Not Null, Foreign Key(refers to a Blog), Indexed|
|`created_at`|Date Time|Not Null|
|`updated_at`|Date Time|Not Null|
<Enter>

