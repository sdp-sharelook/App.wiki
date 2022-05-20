# Edouard
I have refactored my 2 old pull requests to use fragments. I had to get comfortable with all the fragment system. Moreover, I had to use and refactor a new repository where I could save the Words differently and also save the section. I struggle a lot resolving some hilt issues and how to handle the asynchronous request from the database. 
# Albert (Scrum master)
Made changes to the RDTBWordList to actually use all callbacks correctly, that means an additional update and delete etc. Also added a new storage class so we can upload images and view them using a new plugin. 
# Cédric

# Romain
I have created a picture selector that let the user choose if he wants to take a picture online or with his camera. Big refactoring for that, i have 
rewritten the camera class. I have also isolated the permission process, because we were using twice the same lines of code  (code duplication), and they were not working at both places (camera and speechrecognizer)
# Adrian
Created a FragmentScenario for testing. Also fixed (multiple times) problems with coverage, because jacoco doesn't understand hilt. Worked really hard to make coverage higher, and got to ~50%. Maintainability got slightly better because I was repairing everything I was touching, but some sticky problems remain.
# Saged
Redid map marker image popup design because old design was clunky and bad. Pictures are now downloaded from a url. Tried to implement a timeline slider but struggle a lot with the feature slider and using coordinateLayout with mapFragment.
