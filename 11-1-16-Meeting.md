* If we want to develop a Java backend, we would use a Text OCR.
    * Originally in C++, but we can use a Java wrapper.
* We don't know if we don't do a iPhone app development.
    * Assuming we are doing a phone app, we would rather use a Swift OCR tool.

* How we get the pictures is still a question and get the pipeline really high throughput in ways to take advantage of economies of scale for crowdsourcing.
* They have other pilot projects where people catalog a bunch of books at once, but they haven't done crowdsourcing to handle other languages.
* They have tried to make workflows involving tools and software packages with barcode scanners to make things faster.
    * Communication Studies has this big collection of television news recordings going back to the 70s, and they need to digitize the tape and they have an app of using that.
    * Customized version of File Maker Pro.
         * Have pre-printed barcodes that stick on the tapes and that goes up to the server.

* Talk to the cataloguers to see what barcodes they use.
    * For now, continue to experiment and assume we need some sort of OCR.
    * Some tagging transcription interface like Scribe.
        * Way to handle the images easier and give a bunch of functions you can call like drag and drop layout. 
        * Don't have a recognition engine and if it recognizes a language, we will process it that way.

* Let's say something is a different language, how will it recognize that?
    * Support the most popular languages so we can handle most of the books.
    * It will take a lot of time to train Tesseract to learn these new languages.