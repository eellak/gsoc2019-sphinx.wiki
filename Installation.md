The project is implemented in __Ubuntu 18.04.3 LTS__. 

The installation steps follow:

- ```pip3 install -r requirements``` to install all necessary python packages.
- Install CMUSphinx following the steps in this [url](https://bangladroid.wordpress.com/2017/02/16/installing-cmu-sphinx-on-ubuntu/).
- Install [srilm](http://www.speech.sri.com/projects/srilm/).

- Start the flask API with ```./run.sh``` in ```api``` folder.

- Start the ng server with ```ng serve``` in ```angular-ui``` folder.


A Makefile that automates the whole procedure will be created for better convenience.