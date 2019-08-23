The UI of the project is based on angular 8. It is hosted in [https://snf-870034.vm.okeanos.grnet.gr](https://snf-870034.vm.okeanos.grnet.gr). The steps for the acoustic and language model adaptation through the website are below:

- In __Log In__ page, the system reads the user's sent emails and process them in order to be in an appropriate form.

- In __Language Adaptation__ page, the user chooses some parameters of the email clustering. Then, the system clusters the sent emails according to these parameters and creates a language model for each cluster. Our recommended values for the parameters are:
   - Silhouette method
   - Cosine distance metric
   - Sentence level clustering

- In __Acoustic Adaptation__ page, the user has to record his voice dictating some random sentences of his emails. This recording will be used in the acoustic model adaptation, so the more he dictates, the better for the system's accuracy.

- In __Dictation__ page, the user dictates the sentences of the emails he wants and the system outputs the decoded text with and without adaptation. Also, the output of the post-processing system is shown.





