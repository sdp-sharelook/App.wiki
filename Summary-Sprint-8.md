# Edouard
Worked on refactoring all the tests with Hilt to lunch them on robot electric. I had to understand how the robot electric work and how to use Hilt features in a good way. 
# Albert
Worked on restructuring how we save words to the database, they are now automagically saved using gson (yes g not j). Getting data from the database and adding some is supported but more work needs to be done to support all the child listener operations in RTDB.

# Cédric
A lot of works on refactoring tests with Edouard and Adrian on the test team, to make the tests pass on cirrus due to all the problems we have now for 2 weeks. Had to learn how hilt and robolectric is working, tedious job again.

# Romain
Helped on doing the word-map even if sajed did most of the work

# Adrian (Scrum master)
I tried to manage this by making teams, one for the tests, one for the feature. On the test team, we managed to basically refactor all the test except for some garbage ones (OtherSignupTest, FinalSignupTest, we should tell saged he can use the same file for multiple tests next time he is available)
I didn't see much happening in the other team... let's hope they do something.
# Saged
Managed to add map fragment and markers on the map corresponding to the geolocalization of the translations. Also managed to put an image popup when clicking on the marker to show the picture taken at the time. Words were hardcoded in the app, have to change the list of words to get it from the database.