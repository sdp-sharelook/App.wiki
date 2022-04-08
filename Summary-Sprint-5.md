# Edouard
I have linked the translator to the database and to the section. So when you create a section, it creates a space in the firebase database to register the words of that specified section. Thus I also added functionality to register the word with its translation from the translator to a chosen section. I struggle to understand how the coroutines and the communication with the database work. As the interface of Andrian that I have used is not feeding well how I wanted to implement it. Therefore, I will refactor it and upgrade it.
# Albert
Researched different spaced repetition algorithms and decided to go for the supermemo one. Currently implemented a simple caching system and calculation of next review time based on a few paremeters. User quizzing still needs to be implemented so we can actually use it in practice.
# Cédric (Scrum master)
I worked on linking the navbar to the corresponding activity. Navigation is already implanted on android using navigation + fragment. Therefore, I had to transform all the activity into a fragment, and make the test work on it. It took me some hours to do that and make the test works. Currently, I could do Translate, Section and database view. Need some more hours to finish that job.

# Romain
I have finished the integration of the language selector with the translator activity. The speechrecognizer and the text-to-speech are now well bound to input and output language. I have written a few tests for the Language data class, created 
 machers for this new class. The language selection dialog and the language adapter are now well tested in the translatoractivitytest but there is no androidtest for only it now (due to problems with coroutine testing). I will do it in a future sprint. 
# Adrian

# Saged