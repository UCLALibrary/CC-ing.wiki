**Tasks:**
* Research open source tools we can use (Scribe or another tool?).
* Set up AWS so we can start deploying a backend.
* Settle on the backend we want to use (Rails?, Node?, etc.).

**General Notes:**
* Build an OCR module.
* Workflow we want:
    - Books aren't catalogued and they are far away in Wilshire
    - There are two stacks of books and one is stuff they really want to catalogue and the other stack is all the other books they can't even read.
    - They would still like to catalogue them and we could be working with either pile and decide what the priorities are.
    - Someone there will take photos and it should be the inside cover with the title page and have fewer graphics.
    - Has good formatting and it is pretty easy to guess the formatting.
    - They want pictures of the last page to know how long the last book is.
* We are trying to do an assembly line process with this and we want to split it up into photographs first and someone has to figure out how and these just go into the server and those get fed into the crowd sourcing interface.
* Pipeline to catalogue that textbook and it is for upcoming new books and acquisitions.
    - People would have new books coming in and the library will take pictures of that and input it manually.
    - Get the book and type it into a pretty old Terminal system.
    - After it is catalogued, it will be ready to go into the shelves.
* Just working with images of the most important pages, someone can go down and photograph something really quickly until the cataloguing is done.
* People who can translate might not have access to the building, but we still need their help so that's where the online transcription interface comes in.
    - Once they catalogue a book, it will be ready to go into the shelves and the idea of this project is to make this process easier and faster.
* Johnny is assuming that the catalog information is stored in the database, so we have to have that talk between Voyager and the application.
   - Voyager is a SQL database in Java behind the scenes.
   - If you have a bunch of book records, just output them as XML files and it is just a bulk upload and this should be pretty easy once we have data in the right format.
   - Some of the new books when they come in are given a lightweight catalog record.
* **Special case for when a book comes in with a number already on the book, but when we find the database, there is no metadata. Have to update that!**
* Images are already taken and you just take more images and transcribe or check the OCR on the title page.
   - Volunteers right now have to look at the physical book, but we just want them to look at the images of the book.
   - It will be automatic but volunteers double check if the identification is correct or not.
   - Have some way of associating photos with the book.
        * The photos they take are of that book, but it is NOT easy to tell which photo the book came from.
* Type the information into the system and print out the labels right away.
   - They will do a bunch of books at once and they will remember that and they will complete that whole process at that time and type in everything and wait for the printing to finish on that day so we can remember where the book is.
   - No confusion about where the book goes, but it has slow throughput.
   - We don't want to get too bogged down and the images for the OCR won't build a system that won't work for them.
   - Have a system to recognize every image at a time.
   - How much work can be done when someone takes a photo?
       * Put a sticker on that book and say that sticker is 1, for example.
* We don't want to be developing those apps, but we might want to advise on it if that is the way it goes.
   - Some processing instead of just associating those images with the books.
   - The main challenge is that all the writing is NOT in English, so when they take the photo, if it has a sophisticated enough app, it could do OCR right then.
       * The problem is most OCR parses for English!
* Scribe is made for things you can OCR.
   - If you could highlight it and say OCR this, I think it is Cyrillic or some other language for example.
* This technology could be used for a lot of other usages such as image tagging.
* If we could auto-OCR that, we could have a crowd sourcing interface and detect text blocks.
   - This could be highlighted on the page you are seeing.
* Scribe has their own engine of OCR or do they use a third-party OCR.
   - Use a framework for tagging images and provide this functionality.
   - I think this text is in this region and make these interfaces where people can power through large quantities and verify someone's transcription. 
* **Look up open source projects that would best suit our needs! (Should we use Scribe or what do we need to do? Web or mobile?)**
   - OCR is a bit expensive, but it can run on smartphones.
* Play around with the machine learning algorithm and know which one is the title.