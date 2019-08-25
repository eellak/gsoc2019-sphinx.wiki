- __Student application work (Mar 25 - Apr 09)__
  
  Get familiar with all the concepts of the project, read documentation and think about possible extensions. Some useful links follow:
  - [Sphinx](https://cmusphinx.github.io/wiki/)
  - [SRILM](http://www.speech.sri.com/projects/srilm/)
  - [Spacy](https://spacy.io/)
  - [scikit-learn](https://scikit-learn.org/)
  - [Angular](https://angular.io/)
  - [Flask](https://en.wikipedia.org/wiki/Flask_(web_framework))

- __Community Bonding Period (May 6 - May 26)__ :heavy_check_mark:
  - Get to know my mentors better and discuss the project more extensively.
  - Implementation of the baseline part of the ASR system based on the default acoustic and language model, that can be found [here](https://www.dropbox.com/sh/fl6698yfuam54ch/AABx4hHs4P5kFVBGJQQZN_Voa?dl=0).
  - Search for speech datasets (recordings along with their transcriptions) and organize them in order to be in Sphinx standard form.
  - Implementation of a domain specific and a merged (specific + default) language model for each dataset.
  - Evaluation of these models in both datasets. Using the default acoustic model and dictionary, the results are [here](https://github.com/eellak/gsoc2019-sphinx/wiki/Datasets-and-Adaptation).


- __Phase 1 (May 27 - Jun 28)__ :heavy_check_mark:
  - Extension of the the default dictionary using [Phonetisaurus](https://github.com/AdolfVonKleist/Phonetisaurus).
  - Adaptation of the acoustic model in all datasets and evaluation.
  - Implementation of a system that extracts the emails from a user's account.
  - Email classification.
  - Email clustering.
  - Create a personal email dataset for evaluation.

- __Phase 2 (Jun 29 - Jul 26)__ :heavy_check_mark:
  - Improve email clustering. 
  - Implementation of domain-specific language models.
  - Evaluation of all implemented models in real email speech dataset of my mentor.
  - Implementation of the error detector of the correction system.
 
- __Phase 3 (Jul 27 - Aug 26)__ :heavy_check_mark:
  - Implementation of the error corrector of the correction system.
  - Implementation of the flask API.
  - Implementation of the angular UI.