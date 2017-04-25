Image tagging updates
* Bottleneck of figuring out if we are going to use the OCR output at all.

Ankur
* Looking for where to put in the data for the OCR is, but had some trouble.

Jasmine
* Started looking into it last week as well, but Jasmine was busy.

DaLarm, Jeffrey, Matthew
* Image uploader: having issues with uploading but password authentication is good.

Peter
* Looking at code to put into database that scribe uses and it isn't fun to work with....

Jasmine
* If we use Django for an image uploader, would it be easier?
     * **Look for ways to avoid fighting with scribe**
* New zooniverse framework might be more supportive than scribe and could be worth checking out.

* We would not lose a whole lot if we switch over to it, but then again, it might not be easier to work with.
     * We need an API interface to work directly with scribe.
     * See how the JavaScript is sending it back to an API endpoint for scribe if possible, and that's how it is putting in all the marked zones. However, this is NOT user-friendly and it is tough to reverse engineer it.

* Ruby and MongoDB frameworks abstract a lot of details, so we need to figure out how to fix these issues.

* **See if there is a way to hack the marking interface for scribe to call the OCR from there**

* Look at alternatives like zooniverse and see if there is a better option. Compare with our current pieces and we should investigate if we can call the OCR from within the marking interface directly (exploratory work).
    * Don't want to fight with the Ruby framework and the MongoDB anymore and try to work towards some kind of demo to show Todd.

* What do we need to get to the training phase?
    * Jasmine: Just a lot of data.
    * Pretty much have to download it and use it to train the network or whatever model we are using.

* From OCR, we would lose the region information, but people could draw boxes around things (which is especially good for demo purposes).
    * It would be fun to see drawings in real-time for the OCR demo.

**Demo**
- Last week of May or first week of June.