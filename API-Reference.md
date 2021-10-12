### VideoHash class

Only one of the path and URL must be passed, passing both will raise `ValueError`. And if none of them is passed will raise `videohash.exceptions.DidNotSupplyPathOrUrl`.


videohash.**VideoHash**(path=None, url=None, storage_path=None, download_worst=True)

 * creates a VideoHash object that can be used to calculate the video hash value for a video

 * **Parameters:**

> * path - Absolute path of the video file.
> * url - URL of the video file. Every URL that is supported by the youtube-dl or yt-dlp package can be used.
> * storage_path - If you want to provide a storage path for the files created/downloaded by the instance, pass the absolute path to that directory.
> * download_worst - If set to False, download the default quality of youtube-dl/yt-dlp downloader else download the worst quality video possible to save bandwidth. These two downloaders usually default to the best quality available.

### Accessing files created by VideoHash instance

Whenever a VideoHash instance is created, it creates certain directories and files. It should also download the video if an URL is used to calculate the videohash value.
```python
>>> hash1 = VideoHash(url="https://www.youtube.com/watch?v=PapBjpzRhnA", download_worst=False)
```

* accessing the `collage_path` and `collage_dir`
```python
>>> hash1.collage_path
'/tmp/tmprf3g8gqi/temp_storage_dir/jbdz59cjosxf/collage/collage.jpg'
>>> hash1.collage_dir
'/tmp/tmprf3g8gqi/temp_storage_dir/jbdz59cjosxf/collage/'
>>> 
```

* accessing the `frames_dir`
```python
>>> hash1.frames_dir
'/tmp/tmprf3g8gqi/temp_storage_dir/jbdz59cjosxf/frames/'
>>> 
```

* accessing the `video_dir`, `video_download_dir` and `video_path`
```python
>>> hash1.video_path
'/tmp/tmprf3g8gqi/temp_storage_dir/jbdz59cjosxf/video/video.webm'
>>> hash1.video_dir
'/tmp/tmprf3g8gqi/temp_storage_dir/jbdz59cjosxf/video/'
>>> hash1.video_download_dir
'/tmp/tmprf3g8gqi/temp_storage_dir/jbdz59cjosxf/downloadedvideo/'
>>> 
```


### Deleting the storage path

The `delete_storage_path()` method deletes the storage path, please remember that deleting the storage directory will also delete the collage, extracted frames, and the downloaded video.

```python
>>> from videohash import VideoHash
>>> hash1 = VideoHash(url="https://www.youtube.com/watch?v=PapBjpzRhnA", download_worst=False)
>>> hash1.delete_storage_path()

```