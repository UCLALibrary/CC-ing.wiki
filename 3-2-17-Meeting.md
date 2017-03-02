Machine Learning:
* Johnny should lead the charge because he does this for his research
* If we wanted to mess around with it on our own, we can mess around with easy APIs to throw at the Google Image API
* Try for the remainder of the quarter to get some initial direction from Johnny.
* Come up with a machine classifier to guess what the bounding boxes are.
     * Will involve training data to get locations, sizes, and number of characters.
     * To have some degree of success, we need to bootstrap some training data and have a dataset of book covers and metadata about the books, which Amazon gives you.
         * If you run OCR on this cover image, then you know the name of the author is here on the image.
* Depending on how much money and time, you can do it yourself, you can pay someone to label it for you, or bootstrap from existing datasets

Online books and the full text is a way of keeping track of the books, authors, and titles. 
* These book cover images can have an ID that we can match to a record somewhere else, and we should have all of this data combined together.
* Tesseract is already pretty good at guessing this language, but how would you augment the machine learning model to take into account multiple languages.
     * If it is hard to segment the letters out, this would be challenging.

Training Sets
* Figure out a way how to train the data so that we get the machine learning very solid.

Feel free to put in tasks for this.