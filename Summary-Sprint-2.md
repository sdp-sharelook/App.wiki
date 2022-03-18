# Edouard (Scrum master)
I have added tests to the work I have done last week. Moreover, I have added a popup after adding a section where you can edit the name section and select the language of traduction.
# Albert
Started adding tests to user sign-up and login using firebase. Tests were initially integration testing as in making actual firebase api calls and everything was going well. Tests worked but then stopped passing when ran together and after I got that fixed they didn't work on cirrus. A lot of time spent looking at documenation etc but no fix in sight except adapting the testing to use dependency injection
# Cédric
I created the UI related to my work of the past week, and we work on using coroutines for the async tasks. To be able to do correct tests, I used to add IdleResource which can tell to expresso when an async task is done to be able to run the suite of tests correctly. We're now able to select source and target languages, and dynamically translate a text.

# Romain
I implemented the speechrecognition feature also with a small demo UI. It is supposed to ask correctly permissions for record audio, handle errors correctly... My main problem was again testing. I have no idea how im supposed to test that (I also couldn't find how to test permissions requests with Espresso)
I also did quick refactoring in the text-to-speech activity, and isolated the part responsible of speaking in another file.
# Adrian
I started the week with some bugfixes and warning sqashing. Also research for database. I then had to stop all that to learn how to do async in kotlin, then I refactored translator using that knowledge. I wasn't able to start any actual work on the database.