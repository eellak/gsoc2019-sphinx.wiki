In post-processing, our goal is to correct possible errors in asr output, based on the user's emails. A first attempt is to make use of the pos tagging of the given emails. 

```pos_extractor.py``` is used to extract POS tagging of given emails using already trained Greek spacy model.

```
$ python pos_extractor.py -h
usage: pos_extractor.py [-h] --input INPUT --output OUTPUT

Tool for extracting POS tagging of emails

optional arguments:
  -h, --help       show this help message and exit

required arguments:
  --input INPUT    Input directory that contains the email data
  --output OUTPUT  Output pickle file that holds the pos tagging of the corpus
```