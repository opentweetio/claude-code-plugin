---
name: create-post-media
description: Add images or videos to an OpenTweet post by uploading them from a public URL. Use when the user wants to attach an image or video to a post.
---

# Create post media

- Upload: `opentweet_upload_media` with `url`, a public https link to the image or video.
- Formats: JPG, PNG, WebP, GIF, MP4, MOV. Images over 5 MB are compressed to fit X. GIFs max 5 MB.
- It returns an OpenTweet media URL. Pass it in `media_urls` of `opentweet_create_tweet` or `opentweet_update_tweet`.
- X takes up to 4 images or 1 video per post.
- If the user only has a file on their computer, ask them to upload it somewhere public first, or to attach it in the OpenTweet composer at https://opentweet.io.

Do not create or publish the post unless the user asked for it.
