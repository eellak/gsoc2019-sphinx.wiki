For the purposes of the project, a Flask API is implemented that contains the following endpoints:

- __/emails__ (POST): Returns the sent emails of a user.
- __/clustering__ (POST): Clusters the emails of a user using various methods and creates adapted language models.
- __/dictation__ (POST): Converts speech to text using the adapted models of the user.
- __/randomEmail__ (POST): Returns a random email to the user in order to dictate it (used in acoustic model adaptation).
- __/saveDictation__ (POST): Saves a user's dictation for acoustic model adaptation.
- __/adaptAcoustic__ (POST): Adapts the acoustic model in a user's previous dictations.
- __/logOut__ (POST): Removes user data from the database and the filesystem.
