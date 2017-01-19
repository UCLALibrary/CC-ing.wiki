* For Matt + Rails team, work on a dummy page and try to get it annotating stuff purely on the Scribe side.

* OCR server is running and we just need to enhance it to return bounding boxes. Return that data into Scribe, so the OCR is the first person to transcribe the page. The librarian can see the bounding boxes that the text has drawn.

* Need some logic to get images of books so we don't have to necessarily upload them.
     * Run some script using the API and insert that data and put the images themselves into the Scribe workflow.

* Java server won't give info such as author, title, etc.
     * When you configure a Scribe service, you give it a config file.
     * Scribe can give bounding boxes, which you can do image decomposition to do it automatically (hopefully in the near future?)

* Johnny's machine learning libraries:
     * Weka - machine learning library in Java

* Show off Scribe interface ASAP and make it cool!