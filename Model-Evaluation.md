In order to evaluate all the implemented models, an email speech dataset was created using some of the emails of my mentors. It consists of 100 emails, where the 90% was used as a train set and the rest 10% as a test set. The metric to be used is [Word Accuracy](https://en.wikipedia.org/wiki/Word_error_rate).

Before using domain-specific language models, we have the following results:

| Language model  | Acoustic model | Accuracy |
 | :---:  | :---: | :---: |
 | default  | default | 69.07%  |
 | specific  | default | 67.14%  |
 | merged  | default | 79.79%  |
 | merged  | adapted (mllr) | __80.32%__  |
 | merged  | adapted (map) | 76.98%  |
 | merged  | adapted (mllr + map) | 76.63%  |


