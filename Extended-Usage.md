### Downloading the best quality video(if possible from sites like YouTube and Vimeo)
The VideoHash class has a `download_worst` parameter and the default argument is `True`, this is to save bandwidth but sometimes the worst files might have very big black borders and the hash-value might not match. To overcome this issue you can set the argument Value of `download_worst` to False and make youtube-dl/yt-dlp download the best available video.

```python
VideoHash(url="https://www.youtube.com/watch?v=PapBjpzRhnA", download_worst=False) # To download the best video
```

### Deleting the storage path

The `delete_storage_path()` method deletes the storage path, please remember that deleting the storage directory will also delete the collage, extracted frames, and the downloaded video. If you passed an argument to the `storage_path` that directory will **not** be deleted but only the files and directories created inside that directory will be deleted, this is a feature(not a bug) to ensure that multiple instances of the same program are not deleting the storage path while other instances still require that storage directory.

```python
>>> from videohash import VideoHash
>>> hash1 = VideoHash(url="https://www.youtube.com/watch?v=PapBjpzRhnA", download_worst=False)
>>> hash1.delete_storage_path()

```