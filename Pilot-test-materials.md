***
* [Official EAL test materials](#EAL-test-materials)
* [Previous test materials](#Previous-test-materials)
***
<a name="EAL-test-materials"></a>
# Official test materials from the East Asian Library

We now have 2-3 collections of ~100 books each, some already with UCLA Library barcodes and some not, that we can use for official an pilot test, i.e., taking pictures of them and their associated barcodes, using the barcodes to rename the images, and then uploading these images to Scribe. Details are available on [this Google doc](https://docs.google.com/document/d/1uhgcD6KZEzd4DM9jb3XD_CzhqVJgiw5S6jJ9StUoUx8/edit?usp=sharing).

<a name="Previous-test-materials"></a>
# Previous test materials
Until we get actual images of book covers and title pages from the catalogers, we can use one of the Internet Archive’s extensive collections of book cover images for testing -- see for example [https://archive.org/search.php?query=book%20covers](https://archive.org/search.php?query=book%20covers).

**Update as of 3/30/17**
One likely workflow for CCing is that librarians will drop the book page images into a web folder somewhere, maybe hosted by Box (and perhaps with other metadata in different folders and files), and then provide this link to a server-side app via a basic interface that they can use to kick off the process of "ingesting" the images into CCing's OCR->Scribe workflow.

Initial testing of this workflow with Box ran into problems because it's not clear how to get direct download links of the full-resolution versions of the cover images from Box. So for now, we've installed an Apache web server on the AWS machine and are serving the test images from there. The actual location of the images on the server is in /var/www/html/test_images. They are accessible via the web at URLs like the following:

A bunch of book covers from part 9 of the Internet Archive's "Amazon covers crawl":

http://ec2-54-173-153-28.compute-1.amazonaws.com/test_images/

Some old-timey book covers that we tried to serve from Box:

http://ec2-54-173-153-28.compute-1.amazonaws.com/test_images/old_sample/

A bunch more images from Amazon, via the IA:

http://ec2-54-173-153-28.compute-1.amazonaws.com/test_images/amazon/
