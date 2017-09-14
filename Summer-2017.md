## Onboarding steps for new members:
1. Sign up for Library Slack at https://uclalibrary.slack.com/signup (existing members will add you to the #builducla-ccing channel)
1. Send your github account to an existing member to be granted access to the repo (https://github.com/UCLALibrary/CC-ing)
1. Pete will email you other info as needed
1. Look through the documentation and code!

Slides from CCing progress report, June 2017:
https://docs.google.com/presentation/d/1pGWDBy5ff5xHdb0Ys462BXRf0IjP2zNrlt4sBfYiAvw/edit#slide=id.p

## Working documentation/notes:

Jonathan's Notes:
* [notes](https://docs.google.com/document/d/1mXVmuU5Ne-_AvitTR1odBEvj0tOhEBTf3LROIXmfDAQ/edit) about the Scribe data model (useful for figuring out how to integrate OCR/translation data)
* [notes](https://docs.google.com/document/d/1HcaiihWNeR141CgZ5pLRK8wiLglQ_lGF3g5Ti2PiJyI/edit) about Scribe mark classifications (useful for figuring out how to integrate OCR/translation data)
* [notes](https://docs.google.com/document/d/1X_bgGzhpjgzw3Kl_O47oVuUOLTfvv2BD7y7ngK1ss7o/edit) about constructing a request with mark data to Scribe

## Potential summer projects:

1. Translation API implementation (probably Python client-server coding -- need to choose an API (probably Google), figure out how to query it, etc.)
1. Creating a test image set/developing workflow for uploading
1. Continuing work on using the Rails API interfaces to insert transcription data from Tesseract OCR into Scribe
1. Extending Scribe DB schema to include all of the catalog fields, as well as duplicate fields for each field's translation (MongoDB, Ruby/Rails)
1. Exporting data from Scribe and formatting it as catalog input records (probably Python, JSON, XML, MongoDB?)


