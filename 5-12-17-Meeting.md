Highlights:

a) Ankur figured out a way to feed the OCR data into Scribe, by POSTing data to the the classifications/ endpoint. The code is in scribeAPI/ocrBot.rb but it still needs some fine-tuning.

b) Jasmine, Ankur and Pete investigated how to export the marking/transcription data from Scribe. The options are

    - to use the (experimental) data exports feature (https://github.com/zooniverse/scribeAPI/wiki/Data-Exports), or

    - extract it from the DB (it’s in the scribe_api_development/subjects table), either via a client library or processing the data found at http://ec2-54-173-153-28.compute-1.amazonaws.com:8000/subjects

c) We should plan to have Scribe and hopefully the OCR feature ready to demo at a show-and-tell in early June — library admins are excited about it, but need to see a viable product to give more funding to summer BuildUCLA and next year’s program.