You are wasting time on Reddit and you came across the following meme, and now you would like to make your own meme using the original video but how do you find the original video? You can actually ask the OP but let's assume they wouldn't tell you.

<div align="center">

[![With text](https://user-images.githubusercontent.com/64683866/148962547-2016813a-5851-4323-a246-3d5125400ccb.gif)](https://user-images.githubusercontent.com/64683866/148959826-9b83c1ad-f9ef-4054-83df-d420ca318de6.mp4)

<sub>Source: https://www.reddit.com/r/IndianDankMemes/comments/s0bikx/yes_guys/</sub>
</div>

You want to get to the original video, the one just below this line. But how do you make it happen? Unlike images, we don't have any reverse video search services such as TinEye or Google's reverse image search.

<div align="center">

[![Text less](https://user-images.githubusercontent.com/64683866/148963256-138c3170-00f6-48d0-bc1a-2b0862577140.gif)](https://user-images.githubusercontent.com/64683866/148960165-a210f2d2-6c41-4349-bd8d-a4cb673bc0af.mp4)

<sub>Source: https://www.youtube.com/watch?v=sJxDS1QInD0</sub>
</div>


I have not created any reverse video search service but this package can be used to implement a scalable near-duplicate video retrieval (NDVR) system aka reverse video search service.

Videohash works by extracting frames at a default rate of 1 fps from videos then shrinking the frames to a 144x144 pixel square image and finally making a collage of these shrunk frames. The wavelet hash value of the collage is videohash value for the video. 



File Host issue: https://github.com/akamhy/videohash/issues/82