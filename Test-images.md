Until we get actual images of book covers and title pages from the catalogers, we can use one of the Internet Archive’s extensive collections of book cover images for testing: [https://archive.org/search.php?query=book%20covers](https://archive.org/search.php?query=book%20covers).

I downloaded collection 5, which contains 10,000 fairly high-resolution images, and stored it in /home/ubuntu/test_images/ on the AWS server. Note that this folder contains a sample of 100 covers, and the “all/” subfolder contains the full 10,000.

**Update as of 3/10/17** 100 of the test images are available on Box, at this URL:
https://ucla.box.com/s/kanug6fkviyncr9onmjkaq4xew3x4zek
One likely workflow for CCing is that librarians will drop the book page images into a Box folder (perhaps with other metadata in different folders and files), set the folder's permissions to public, and then provide this link to a server-sie app via a basic interface that they can use to kick off the process of "ingesting" the images into CCing's OCR->Scribe workflow.