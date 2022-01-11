You are wasting time on Reddit and you came across the following meme, and now you would like to make your own meme using the original video but how do you find the original video? You can actually ask the OP but let's assume they wouldn't tell you.

<div align="center">

[![With text](https://user-images.githubusercontent.com/64683866/148962547-2016813a-5851-4323-a246-3d5125400ccb.gif)](https://user-images.githubusercontent.com/64683866/148959826-9b83c1ad-f9ef-4054-83df-d420ca318de6.mp4)

<sub>Video: https://user-images.githubusercontent.com/64683866/148959826-9b83c1ad-f9ef-4054-83df-d420ca318de6.mp4</sub>

<sub>Source: https://www.reddit.com/r/IndianDankMemes/comments/s0bikx/yes_guys/</sub>
</div>

You want to get to the original video, the one just below this line. But how do you make it happen? Unlike images, we don't have any reverse video search services such as TinEye or Google's reverse image search.

<div align="center">

[![Text less](https://user-images.githubusercontent.com/64683866/148963256-138c3170-00f6-48d0-bc1a-2b0862577140.gif)](https://user-images.githubusercontent.com/64683866/148960165-a210f2d2-6c41-4349-bd8d-a4cb673bc0af.mp4)

<sub>Video: https://user-images.githubusercontent.com/64683866/148960165-a210f2d2-6c41-4349-bd8d-a4cb673bc0af.mp4</sub>

<sub>Source: https://www.youtube.com/watch?v=sJxDS1QInD0</sub>
</div>


I have not created any reverse video search service but this package can be used to implement a scalable near-duplicate video retrieval (NDVR) system aka reverse video search service.

Videohash works by extracting frames at a default rate of 1 fps from videos then shrinking the frames to a 144x144 pixel square image and finally making a collage of these shrunk frames. The wavelet hash value of the collage is videohash value for the video. 

Before going into further details about the working of videohash first let's **notice the dissimilarities in the above two videos**.

<div align="center">

[![combined](https://user-images.githubusercontent.com/64683866/149014392-3114b1f9-1952-4542-af2d-751035ef48f2.gif)](https://user-images.githubusercontent.com/64683866/149014392-3114b1f9-1952-4542-af2d-751035ef48f2.gif)

</div>

The original post by Ronaldo didn't have any text which was added by the person who made the meme. Also, notice the crops. The original video has an image of his child but the cropped video in the meme doesn't. Also, there are obvious changes in the aspect ratio because of the cropping.

### Extraction of frames

Frames are extracted by the [framesextractor.py](https://github.com/akamhy/videohash/blob/main/videohash/framesextractor.py) module, which calls the FFmpeg to detect the amount of cropping to remove the black bar aka letterboxing. And again calls the FFmpeg to remove the black bars, extract frames and reduce the frame size to 144x144, these 3 tasks are done simultaneously.

Frames of the meme video.
<div align="center">

![video_frame_0000001](https://user-images.githubusercontent.com/64683866/148976266-d81fd614-f739-4859-98dc-cb6191813774.jpeg)
![video_frame_0000002](https://user-images.githubusercontent.com/64683866/148976271-46945079-44e4-40e5-8f2d-bf713330f886.jpeg)
![video_frame_0000003](https://user-images.githubusercontent.com/64683866/148976273-b50321ac-7b84-4fac-935b-0f8992cb4373.jpeg)
![video_frame_0000004](https://user-images.githubusercontent.com/64683866/148976274-6251ad7f-1076-495c-b326-845ffe87dd53.jpeg)
![video_frame_0000005](https://user-images.githubusercontent.com/64683866/148976276-1826406b-6a47-454f-89e5-e4c3818df5f3.jpeg)
![video_frame_0000006](https://user-images.githubusercontent.com/64683866/148976280-50ee1950-6ddc-4be3-b9dd-246c9d61e5d9.jpeg)
![video_frame_0000007](https://user-images.githubusercontent.com/64683866/148976282-c22c7b92-0e50-42f2-a233-418abf84996c.jpeg)
![video_frame_0000008](https://user-images.githubusercontent.com/64683866/148976284-ee260ce4-5089-4a32-bb69-5c3ea01dd2c2.jpeg)
![video_frame_0000009](https://user-images.githubusercontent.com/64683866/148976288-bca0119b-23ed-434c-8266-6b2ebb6f7922.jpeg)
![video_frame_0000010](https://user-images.githubusercontent.com/64683866/148976290-096cb6fa-51f1-4921-a201-cff54e527b46.jpeg)

</div>

Frames of the original video.
<div align="center">

![video_frame_0000001](https://user-images.githubusercontent.com/64683866/148976655-248f6a23-a465-4d55-a84b-2245faacbb31.jpeg)
![video_frame_0000002](https://user-images.githubusercontent.com/64683866/148976661-b8c84cf0-05d7-49d1-b4d5-403dff4d122a.jpeg)
![video_frame_0000003](https://user-images.githubusercontent.com/64683866/148976664-e2f527f5-929e-4bce-aeac-401db60ab820.jpeg)
![video_frame_0000004](https://user-images.githubusercontent.com/64683866/148976668-1c25410c-1b75-422a-81af-2772ba1f6deb.jpeg)
![video_frame_0000005](https://user-images.githubusercontent.com/64683866/148976672-390dfbcc-7bf8-4483-afe1-5b746cbb4b93.jpeg)
![video_frame_0000006](https://user-images.githubusercontent.com/64683866/148976674-fb08a186-1a71-4175-81a3-206a08d80c66.jpeg)
![video_frame_0000007](https://user-images.githubusercontent.com/64683866/148976678-3d63b2f2-f5e8-4286-88e9-991d87242fbf.jpeg)
![video_frame_0000008](https://user-images.githubusercontent.com/64683866/148976681-eec2182b-a403-45e4-9aa5-b51ef66b8ed6.jpeg)
![video_frame_0000009](https://user-images.githubusercontent.com/64683866/148976683-9dc073ab-b3fc-46bf-9ca0-40af39520baa.jpeg)
![video_frame_0000010](https://user-images.githubusercontent.com/64683866/148976685-0b9bb2af-8f9b-41fd-92aa-ce9765e69366.jpeg)

</div>

### Making of collage

The collage of the frames is generated by the [collagemaker.py](https://github.com/akamhy/videohash/blob/main/videohash/collagemaker.py) module. It created the collage of the frames by sorting them according to the timestamp in the video and ensuring that the collage is square-shaped.

Collage generated from the frames of the meme video.
<div align="center">
<img src="https://user-images.githubusercontent.com/64683866/148977374-f411efd4-ad3c-4923-8f33-d407a4d08fd4.jpg" alt="meme collage" width="600"/>
</div>

Collage generated from the frames of the original video.
<div align="center">
<img src="https://user-images.githubusercontent.com/64683866/148977448-ec54d332-dee4-487b-96a1-ca10844b6dbb.jpg" alt="original video collage" width="600"/>
</div>

### Wavelet hash of collage

The final step is to calculate the hash value of the collage, which is in fact an image. We've reduced the problem of video hashing to that of the already solved problem of images hashing. The package calculates the wavelet hash value for the collage. Read more about wavelet hashing at <https://fullstackml.com/wavelet-image-hash-in-python-3504fdd282b5>.

### Code

All the above stuff can be done using three lines of Python. Try:

```python
import videohash

vh1 = videohash.VideoHash(url="https://user-images.githubusercontent.com/64683866/148959826-9b83c1ad-f9ef-4054-83df-d420ca318de6.mp4")

vh2 = videohash.VideoHash(url="https://user-images.githubusercontent.com/64683866/148960165-a210f2d2-6c41-4349-bd8d-a4cb673bc0af.mp4")

print(vh1 - vh2)

print(vh1 == vh2)
```
<sub>Run @ https://replit.com/@akamhy/ronaldo-videohash#main.py</sub>

Output
```bash
0
True
```