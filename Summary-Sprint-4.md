# Edouard
I have added an activity that detects the text on the image. I have used firebase machine learning to do it. Actually, it was hard to use the recognizer that detects the text and especially to create an instance of an Image needed for it. Firstly, I made a button that opens the camera to take pictures but the picture was always blurry so it was very difficult to read. I have thus taken a precise image to test if my code was working.
# Albert

Mostly changes style values, added custom colors generated using material ui theme generator.Also added material ui components which I used to add the navigation drawer.Hopefully we'll be able to fully switch to using the material ui colors so that we can have as many themes as we want.
# Cédric
I have completed the SectionDetailActivity to permit to load word and their translation into the appropriate sections. It tooks me a lot of time to navigate into the tutorials to know how to do it properly. 
# Romain
I have started to create a "language selector" (a dialog with a searchbar, flags, sorted languages...). This feature was really too big for one week, so I  coudln't finish correctly the integration of this feature with the already available features, i couldn't write tests for it, and i broke a few tests with it. That's why I merged no PR this sprint.  I'll do testing and finishing integration for all this next week.
# Adrian
I have tried to make tests for my previous database implementation. Turns out it was untestable: had to redesign it into a repository pattern, which makes the things that use it testable. However everything that talks directly to firebase remains untestable, which is most of my code. 😢 I will ask during the meeting how exactly we can test that efficiently.
# Saged
I hdded a camera feature that opens the camera, takes a picture and saves it. There was an unexpected bug that took a lot of time to fix and did not leave enough time to thoroughly test the camera. Few more tests are needed.

