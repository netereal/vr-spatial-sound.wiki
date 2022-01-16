## Description of the scene 
* Simple room that doesn’t distract the user from the objects 
* A white tables in the middle of the scene 
* A portable radio (colorful) placed on the table 
* Plates (colorful) placed on the table 
* A funny bird sitting 

### 3D Modeling
So we started our implementation by creating an environment. 3D modeling was done using 3DsMax software in combination with Corona. The resulting model is shown on images below: 
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/room_01.png)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/room_02.png)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/room_03.png)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/room_04.png)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/room_05.png)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/room_06.png)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/room_07.png)

But then some complication has occurred with transferring the model into unity. The beautiful textures did not transfer as expected. See the image above.
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/room_fail.jpg)

So, we tried to figure our way out. With the help of unity documentation, we created a pipeline between unity and 3ds-max, but that did not help. Then we assumed that the textures were too complex to transfer to unity the way we modeled them. Then we followed some best practices in preparing the textures to be transferred correctly. So, we baked the textures, which is basically simplifying it to just one wrap-up image, and re-applied them in 3ds-max. That, unfortunately, did not solve our problem either. The solution we took was re-applying the textures to prefabs in unity. This is how it came out:
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/unity_room01.png)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/unity_room02.png)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/unity_room03.png)

We were quite satisfied with the result and decided to move on to setting up the intractable elements.

### Audio 
We looked up the audio with a free license and collected the audio for every interactable object (bird, plates, radio, etc.). With the help of software, we filtered out the high frequencies in accordance with the most common hearing loss that people can have (about 90% of hearing loss is like that). You can compare the difference below:
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/small_ceramic_break.mov)
![](https://github.com/netereal/vr-spatial-sound/blob/main/wiki_imgs/small_ceramic_break_loss.mov)

### Interactables
So, the intention was to play a sound when the plate hits the ground. We divided the plates into blue and red ones. Blue ones, when breaking, make a normal sound. The red ones have a hearing loss filter applied and showcase how a person with hearing loss perceives the high-peached sound. For that, we created a class "CollisionAudioPlay" that plays the sound that is attached to an object upon colliding. For each plate we attached the sound and the script.

