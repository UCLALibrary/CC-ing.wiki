1. SSH to the server
2. Run $ mongo
3. Type 'use scribe_api_development' to connect to the Scribe DB
4. To see the available database tables ("collections" in Mongo parlance), type 'show collections'
5. To list the items in a given collection, e.g., the subjects collection, type 'db.subjects.find()'

Other potentially interesting collections:
* > db.classifications.find()
* > db.subject_sets.find()
* > db.workflows.find()