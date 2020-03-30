# Sankaku Channel Info

## Tagging possibilities

[[/images/sank-chan-options.png]]

### Order by [tags=]
* Popularity [order:recently_voted]
* Date (default) [<nothing>]
* Quality [order:recently_voted]
* Random [order:random]
* Recently Favorited (needs logged in user)
* Recently Voted (needs logged in user)

### Date [tags=]
* All time (default) [<nothing>]
* Daily [date:29.03.2020]
* Weekly [date:23.03.2020..29.03.2020]
* Monthly [date:23.03.2020..29.03.2020]
* specific date
* specific period

### Rating [tags=]
* safe [rating:s]
* questionable [rating:q]
* explicit [rating:e]

allows multiple ratings (inclusive or syntax)
[tags=rating:s+rating:q+rating:e]

### Threshold
* 1-5 [tags=threshold:1]

### Size [tags=]
* Any (default) [nothing]
* Large [large_filesize]
* Huge [extremely_large_filesize]
* Long [long_image]
* Wallpaper [wallpaper]
* 16:9 [16:9_aspect_ratio]
* 4:3 [4:3_aspect_ratio]
* 3:2 [3:2_aspect_ratio]
* 1:1 [1:1_aspect_ratio]

### File type [tags=]
* any (default) [<nothing>]
* video [file_type:video]
* animated gif [file_type:gif]

### Recommended for [tags=]
* Username [recommended_for:<user>]
* other post [recommended_for_post:<post_id>]
### Favorited by [tags=]
* Username [fav:TriFerd]

### Uploaded by [tags=]
* Username [user:TriFerd]

### Post by ID [tags=]
[post:<id>] (show post on site) [https://chan.sankakucomplex.com/post/show/<id>]
---

## Tags (old API)

POSTS

List
The base URL is /post/index.xml.
- limit How many posts you want to retrieve. There is a hard limit of 100 posts per request.
- page The page number.
- tags The tags to search for. Any tag combination that works on the web site will work here. This includes all the meta-tags.

Create
The base URL is /post/create.xml. There are only two mandatory fields: you need to supply the tags, and you need to supply the file, either through a multipart form or through a source URL.
- post[tags] A space delimited list of tags.
- post[file] The file data encoded as a multipart form.
- post[rating] The rating for the post. Can be: safe, questionable, or explicit.
- post[source] If this is a URL, Danbooru will download the file.
- post[is_rating_locked] Set to true to prevent others from changing the rating.
- post[is_note_locked] Set to true to prevent others from adding notes.
post[parent_id] The ID of the parent post.
- md5 Supply an MD5 if you want Danbooru to verify the file after uploading. If the MD5 doesn't match, the post is destroyed.
If the call fails, the following response reasons are possible:
- MD5 mismatch This means you supplied an MD5 parameter and what Danbooru got doesn't match. Try uploading the file again.
- duplicate This post already exists in Danbooru (based on the MD5 hash). An additional attribute called location will be set, pointing to the (relative) URL of the original post.
- other Any other error will have its error message printed.
If the post upload succeeded, you'll get an attribute called location in the response pointing to the relative URL of your newly uploaded post.

Update
The base URL is /post/update.xml. Only the id parameter is required. Leave the other parameters blank if you don't want to change them.
- id The id number of the post to update.
- post[tags] A space delimited list of tags.
- post[file] The file data encoded as a multipart form.
- post[rating] The rating for the post. Can be: safe, questionable, or explicit.
- post[source] If this is a URL, Danbooru will download the file.
- post[is_rating_locked] Set to true to prevent others from changing the rating.
- post[is_note_locked] Set to true to prevent others from adding notes.
- [b]post[parent_id] The ID of the parent post.

Destroy
You must be logged in to use this action. You must also be the user who uploaded the post (or you must be a moderator).
- id The id number of the post to delete.

Tag History
This action retrieves the history of tag changes for a post (or all posts). The base URL is /post/tag_history.xml.
post_id Specify if you only want the tag histories for a single post.
limit How many histories you want to retrieve.
page The page number.

Revert Tags
This action reverts a post to a previous set of tags. The base URL is /post/revert_tags.xml.
- id The post id number to update.
- history_id The id number of the tag history.

Favorites
This action finds all the users who have favorited a post. The base URL is /post/favorites.xml.
- id The post id number to query.

Vote
This action lets you vote for a post. You can only vote once per post per IP address. The base URL is /post/vote.xml.
- id The post id number to update.
- score Set to 1 to vote up and -1 to vote down. All other values will be ignored.
If the call did not succeed, the following reasons are possible:
- already voted You have already voted for this post.
- invalid score You have supplied an invalid score.