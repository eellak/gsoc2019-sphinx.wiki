The UI of the project is based on angular 8. It is hosted in [https://snf-870149.vm.okeanos.grnet.gr](https://snf-870149.vm.okeanos.grnet.gr). 

__Note:__ Till now, we use self-signed ssl certificates for both the webpage and the API. As a result, before using the webpage, the user should give permission in both of them by entering https://snf-870149.vm.okeanos.grnet.gr and https://snf-870149.vm.okeanos.grnet.gr:5000 and clicking Advanced and Proceed to url.


The steps for the acoustic and language model adaptation through the website are below:

- In __Log In__ page, the system reads the user's sent emails and process them in order to be in an appropriate form.

<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/log-in/1.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/log-in/2.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/log-in/3.png" />

- In __Language Adaptation__ page, the user chooses some parameters of the email clustering. Then, the system clusters the sent emails according to these parameters and creates a language model for each cluster. Our recommended values for the parameters are:
   - Silhouette method
   - Cosine distance metric
   - Sentence level clustering

<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/language/1.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/language/2.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/language/3.png" />

- In __Acoustic Adaptation__ page, the user has to record his voice dictating some random sentences of his emails. This recording will be used in the acoustic model adaptation, so the more he dictates, the better for the system's accuracy.

<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/acoustic/1.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/acoustic/2.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/acoustic/3.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/acoustic/4.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/acoustic/5.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/acoustic/6.png" />



- In __Dictation__ page, the user dictates the sentences of the emails he wants and the system outputs the decoded text with and without adaptation. Also, the output of the post-processing system is shown.

<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/dictation/localhost_4200_dictation.png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/dictation/localhost_4200_dictation%20(1).png" />
<img src="https://github.com/eellak/gsoc2019-sphinx/blob/master/docs/pics/dictation/localhost_4200_dictation%20(2).png" />






