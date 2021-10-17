### Downloading the best quality video(if possible from sites like YouTube and Vimeo)
The VideoHash class has a `download_worst` parameter and the default argument is `True`, this is to save bandwidth but sometimes the worst files might have very big black borders and the hash-value might not match. To overcome this issue you can set the argument Value of `download_worst` to False and make youtube-dl/yt-dlp download the best available video.

```python
VideoHash(url="https://www.youtube.com/watch?v=PapBjpzRhnA", download_worst=False) # To download the best video
```