Updates
* Photo uploading - Jeff doesn't have the image uploading yet, but he found the code that corresponds to that and there are three methods of loading the subjects and redirecting that to our own database.
* Jasmine - calling the Tesseract API. Where do you call it from?
     * How do we actually invoke this?
     * Do it before Rails gets involved at all so use a script or server interface to run it on a bunch of images.
     * Pre-analyze all these things and it is NOT a real-time analysis anymore and bash processing or Python should be fine.
     * Real-time when a new image is uploaded and we could call it and pass it into Scribe.
* How would we know if there is a new file showing up?
     * Not sure yet. Might be another REST call to do this.

Johnny - if we have 10,000 images, we could store it in a database and use the interface to load the image and do annotations on those images.
* Technically we don't even need the REST API but it is nice to have! 
* Get that working first and then eventually put real-time updates.

Peter - have it decoupled and then have metadata analysis with annotation interface and hopefully we can use it.

Ankur - we need what the response for the Tesseract actually means. A bunch of slashes and numbers and figure out what it actually means.

* Scribe doesn't have to call Tesseract anymore. It just needs information processed by Tesseract.
* Figure out where the database is stored.

We should know what Scribe does to zoomify the image and figure out what they are putting on s3. 

Spring is a Java-based server sort of like Tomcat. Where does it put its files?
* The project has a resource folder where we put all the files.

Publicly accessible Box URLs?
* We want a folder with a bunch of images in it that is accessible through a hyperlink!
* We should have a Scribe interface and we can use a link to find wherever the file is and choose to run Tesseract on them.

Need the test images somewhere to make it accessible. Put it on a Box or Google Folder.

Machine Learning
* Use Scribe to annotate these and figure out Title, Author, Publisher, etc.
* Should have Cataloging page and a Title page and possibly the number of pages.
* If humans come in, give them the box to do it manually.
* Could possibly use Clarifai API
* Perform classification tasks as a proof-of-concept, which hopefully could gain traction.
* Data project at first and then it will become a software engineering project.

Software Frameworks
* Once they finish the work, we have the algorithm in Java before we store it into the database.
* Either a separate Python service or we can build the classification in Java.
      * Java would be done using Waka

TODO:
* Figure out where all the metadata is going to and do more digging through the source code.