# Edouard
I have added an edit button to be able to change the title and the language of the section. Moreover, I have added a delete button to delete the section you want. The hard work was to link the popup to the edit button and to recover the flag from the spinner. Also, I took a will to understand where I had to write the code to use the pop-up binding and communicate between the recycler view and the popup.
# Albert
Added a new class called AuthProvider that creates an abstraction layer between authorization in app and the firebase authorization service. This allows for testing without any network calls.
# Cédric
I have added the detect language features which by calling the mlkit API, allow to detect the source language typed, and therefore translate it. This option is the default one on openning the app.
# Romain
I merged the tts activity and the sr activity into the translator activity for usability. I also edited the speech recognizer to allow real time recognition.  I created a new activity NavigationMenuActivity for navigation with a hamburger menu in every other activity. I wrote a few tests to increase coverage
# Adrian
I linked the realtime database. Took me way too long to figure out the async implementation, so I made a naive implementation so that it works. After 12 hours of work, we can read from database, and I didn't have the heart to do another triple injection for tests. So the coverage is low.
# Saged
Added Fields to the Sign Up Activity and instaured checks on entered values. Did not figure out a way of testing correct appearance of error messages in the UI. Wrote tests that interacts thoroughly with the UI without crashing.