    sudo apt-get install espeak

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


http://www.ti.com/lit/ds/symlink/tl082-n.pdf

| pin | TL082 | TL082 | pin |
|---|---|---|---|
|  signal to L293d motor driver  | Output A | V+ | +5v |
| Speaker out from PAM 8406   | Inverting Input A | Output B |  |
|  Speaker in from PAM 8406 | Non-Inverting Input A | Inverting Input B |  |
| gnd  | V- | Non-Inverting Input B |   |

PAM 8406 -> [PAM8406 MiNi Amplifier Board Module(5W+5W) D Class Amplifier Board](https://www.amazon.com/gp/product/B017CWRYD4/) )
