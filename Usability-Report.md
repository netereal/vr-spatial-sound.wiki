# Study Setup 
We conducted a small usability study with four students. The prototype was a fully functional MVP version. Because of hardware restraints we had to present the demo on screen, but provided headphones for the participants to experience the sound. Because our project is mainly focused on the 3D audio aspect of VR we see little effect of not having the demo on the VR headset at this stage. In order to collect qualitative and quantitative data we created a questionnaire followed by a semi-structured interview.

## Questionnaire 
For the questionnaire we used a matrix letting the user rate different aspects on a five steps scale from very bad to very good. The aspects including immersion and interaction among others are shown in the picture below.
![](https://hoerportal24.de/temp/Question1.png)
Next up we used the System Usability Scale (SUS) to get a Usability-Score for our prototype to put into relation. The SUS consists of ten statements the participant needs to rate on a five step scale from strongly disagree to strongly agree. Because it is a widely used questionnaire element we are able to get meaningful feedback about our prototype without a lot of test samples. The SUS is pictured below.
![](https://hoerportal24.de/temp/Question2_SUS.png)
To put the above ratings into context we added concrete questions that are aimed to discover further insights. We asked about aspects the participant likes and does not like and why. Also we asked if any behavior of the prototype was unexpected to them and why. As for the last question we wanted to make sure our prototype is capable of demonstrating the impairment of a hearing loss and asked the participants it that goal was fulfilled, partially fulfilled or completely missed and why, respectively why not.

## Semi-structured Interview
With the semi-structured interview we discussed topics that came up during the demo of our prototype and explored them further. The participant was asked to talk about his experience in general and explain behavior observed by the interviewer during the demo. Those interviews gave very important insights that are listed in this usability report.

# Evaluation
In this section we want to show our raw results collected with the questionnaire. Interpretation and findings of those results will be summarized in the next chapter.

## Overall Impression
### Experience
* 3x good
* 1x very good
### Immersion
* 1x bad
* 1x average
* 2x very good
### Learnability
* 1x good
* 3x very good
### Guidance
* 1x average
* 1x good
* 1x very good
### Interaction
* 1x average
* 1x good
* 1x very good
### Design
* 1x good
* 2x very good
### Function
* 3x good
* 1x very good

The diagram below shows the original export from Google Forms.
![Original export from Google Forms](https://hoerportal24.de/temp/Results1.png)

## System Usability Scale (SUS)
The SUS was completely filled out by all of the four participants. The overall score is 71.875 out of possible 100 points, which makes it a good usability, with the possibility to improve it. Insights on aspects that must be improved will be listed in the following section. It being a first prototype and considering the technical constraints needs to be heeded.
![](https://hoerportal24.de/temp/Result2_SUSscore.png)

## Likes and Dislikes
### Those are the aspects listed participants did especially like:
* Idea overall
* Room design
* Color distinction between hearing loss object and the real sounding ones works very good (2x)
* Impression of 3D Audio with the radio localization

### Those are the aspects listed participants did not like:
* Playing all of the constant sounds (radio, bird) simultaneously confuses and makes it hard to distinguish between sounds (3x)

## Behavior of the application in general
* Nothing unexpected happened (3x)

## Demonstration of hearing loss
Two participants said yes, because you can hear a clear difference between the objects with hearing loss sound and the natural sounding ones. Dull and muffled compared to the normal ones with richer sound. One of the participants saw the impairment a hearing loss generates only partially clear. The plates work fine, but the differentiation of the birds was not that clear because from a temporal point of view they where to far apart. The participant suggested that using some kind of toggle option on the object itself would help with that issue.
![](https://hoerportal24.de/temp/Result3.png)

## Further Results from the follow-up Interview
* Listening to sounds you know makes it easier to recognize the hearing loss.
* Impairments are on a spectrum, show them.
* Spatial sound not perfect. Room reflections are missing.
* Add a speech signal to the radio.
* Give some kind of visual representation of the sounds (show a frequency spectrum).
* UI would make the demo more complicated and less straight forward. Interaction elements on the objects are fine.
* Bird in hearing loss mode was barely hearable for one participant. Could indicate hearing loss.
* Toggling the bird between hearing loss an normal sound would be better than having two simultaneously singing.
* Bringing in even more stations with different every day objects would make it even more fun.
* Give multiple ways of moving around the room, like teleporting and walking.

# Results and Interpretation
In general it seems that the hearing loss demo is a great way to make people aware of hearing loss. The scene however needs to further improved in order to optimize the experience the user has. Multiple sounds played from different objects in the same room at the same time make it hard for the user to distinguish between the different sources and recognize the hearing loss. Because that is exactly what happens in real life the demo must isolate the different sounds and make it possible for the user to listen closely to one specific object. Using the color coding for the plate seems to be a great way of quickly demonstrating the difference. Having sounds located in different positions makes it even more impressive because of the 3D audio impression generated. The SUS score of 71.875 shows a very good basis to work on. The two worst rated categories "I think that I would like to use this app frequently." and "I think that I would need assistance to be able to use this app." can be addressed by looking at the goal of the concept itself. The demo is aimed to be used in a hearing store together with a supervisor. Therefore at this stage the application is neither planed to be used regularly nor it is aimed getting used by the unexperienced user without a support staff. During the interview it was clearly noticeable that most of the participants where able to distinguish the different sounds. But in one case the bird with hearing loss and without sounded the same to the participant. This might be a first indication that this application can actually detect hearing loss with this simple simulation. Because the bird sounded very similar to the participant in both modes it is more than likely that there is a mild hearing loss involved. Further investigation of this are planed. In the picture below we visualized the impact of a mild hearing loss on hearing a bird sing. Because one, in frequency similar hearing loss was simulated 
this could cause the differentiation problem. The results in general show that our prototype is capable of meeting our initial goal. Demonstrating a hearing loss to a normal hearing person in a hearing aid store context.
![](https://hoerportal24.de/temp/HearingLossBird.jpg)


# Further Work
The resulting steps are:
* Change the behavior of sound sources to better differentiate between them.
* Optimize the radio with hearing loss mode and speech, as well as a quick mute option from the distance.
* Let the bird react to the approaching participant instead of singing constantly.