# attempts with microsoft bing
[Microsoft Bing Text-to-speech](https://www.microsoft.com/cognitive-services/en-us/Speech-api/documentation/API-Reference-REST/BingVoiceOutput#Introduction)

[subscription keys here](https://www.microsoft.com/cognitive-services/en-us/subscriptions)

[github sample code](https://github.com/Microsoft/Cognitive-Speech-TTS/tree/master/Samples-Http)

# attempts with espeak

`sudo apt-get install espeak`

If you are using python 2

    wget https://pypi.python.org/packages/source/p/pyttsx/pyttsx-1.1.tar.gz
    gunzip pyttsx-1.1.tar.gz
    tar -xf pyttsx-1.1.tar
    cd pyttsx-1.1/
    sudo python setup.py install

If you are using python 3

    sudo apt-get install python3-pip   (this may not be necessary python)
    sudo pip install pyttsx

or

    wget https://bootstrap.pypa.io/ez_setup.py -O - | sudo python3
    wget https://pypi.python.org/packages/source/p/pyttsx/pyttsx-1.1.tar.gz
    gunzip pyttsx-1.1.tar.gz
    tar -xf pyttsx-1.1.tar
    cd pyttsx-1.1/
    sudo python3 setup.py install
