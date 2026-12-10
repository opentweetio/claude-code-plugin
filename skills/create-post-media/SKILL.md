---
name: create-post-media
description: Add images or videos to an OpenTweet post from a public link. Use when the user wants to attach an image or video to a post.
---

# Create post media

- Upload: `opentweet_upload_media` with a public link to the image or video.
- Formats: JPG, PNG, WebP, GIF, MP4, MOV. Images over 5 MB are compressed to fit X. GIFs max 5 MB.
- It returns an OpenTweet media link. Pass it in `media_urls` of `opentweet_create_tweet` or `opentweet_update_tweet`.
- X takes up to 4 images or 1 video per post.
- If the user only has a file on their computer, ask them to upload it somewhere public first, or to attach it in the OpenTweet composer.

Do not create or publish the post unless the user asked for it.
