Kenta
* API is done
* Testing would be nice.
* Switch over to scribe and figuring out how to set it up.
* See images with the Spring server is on Ubuntu so that should be good.

Matthew
* Updated content
* Changed parameters to our needs
* Need arbitrary images to test before running OCR
* Ultimate goal is to get OCR working

Peter
* Uploaded test book covers
* We need to figure out how to run the backend server and actually look at the images.
* Images are on the server now to test with and we were wondering how to actually see them.
* Once we put them into scribe
* Build infrastructure so that the images are somewhere on the server and use the REST service so that we can OCR them and other things can access them.
* Figure out from reversing scribe documentation.
* How should these boxes go in the internal storage, and probably go into the Mongo database.

Goals:
* Try to put it on EC2 demo.
* Figure out if scribeAPI has an open API to handle requests from Spring server.