Ankur Updates
* Script that keeps going every day and checks
* Added the feature where it OCR's each new image it finds but every time it does OCR, it crashes half the time and we would have to restart the OCR service.
    * Mostly OCR crashing, so no issue with Scribe.
    * Sometimes, Scribe also crashes but half the time, it crashes.
* Good to troubleshoot it a bit and see if there were any log files that would be helpful.

Jasmine Updates
* Get the OCR data into Scribe and writing the Ruby script for the machine learning part.
* Figuring out how these massive codebases work and how to get your data into it and doesn't break too many things.

Matthew, Jeffrey, DaLarm Task Updates
* devise gem is already used in Scribe but it is too much to extend for the purposes of our GUI.
* Bulk uploader is a browser dependent feature.
    * Get it working for one image right now
* Make login usable
* Add a feature to specify the language.

Export format is not as important as what the mechanism is or what the interface is to kick off the process of exporting out of Scribe.

Jasmine
* Get the metadata and then upload these photos to Scribe and she will talk to Johnny more and build a classifier for that.

Goals
* See how much code we can reuse and become a standard things on whatever images you have and see if you can pull out text and stuff.
* Figure out if we can ingest more data into Scribe and Peter will go talk to the cataloguers to see if our project is something that is viable for them.