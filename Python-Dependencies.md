In order to upload tweets, you have to run the uploadTweetsFromJSON.py script.

    python3 uploadTweetsFromJSON.py -c somelab.conf -v -d /var/collect/twcap/captures/Belgium\ Combined


However that needs certain python libraries to be installed

    sudo apt-get install python3-pip
    pip3 install requests
    git clone https://github.com/mysql/mysql-connector-python.git
    cd mysql-connector-python
    python3 ./setup.py build
    sudo python3 ./setup.py install