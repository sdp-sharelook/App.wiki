# Edouard
I have added the Section activity Layout and designed it so the user can add sections. The main problem was to let the user create many sections and thus have a library with all the sections. To do so, I have used a recyclerView. Also, I had to add the fact that each section is clickable and open their own layout.

# Albert (Scrum master)
Added 2 new activities: signup and login activity with firebase integration.

# Cédric
First job was to create the translate API which will allow to translate a msg from a source language to a destination language. I wanted to use Google Translate API, but after some hours of test, it appears that it wasn't supported for Android. Then, in the documentation, they are saying that we have to look at firebase, which redirect me into using Mlkit libraries. This took me couple of hours to implant this.

# Romain
I implemented the text-to-speech feature and integrated it with an UI in which you can choose the pitch, the speech rate and the language. My main problem was writing tests for a such feature. I wrote a test that just interracts with UI items without asserting anything (except that it is crash-free)

# Adrian
I designed the data structure for a collection of Words, then the abstraction for saving them to permanent storage. I also implemented that abstraction for local internal storage. No problems here, but it was kinda scary to "work in the dark" because nobody had pushed any of their work until I was already done. I had to make assumptions on how we would want to abstract Words.