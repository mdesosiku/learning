example_chat
=========

[![PyPI version]][PyPI] [![Build Status]][Travis CI] 

A DNS forwarder using [Shadowsocks] as the server.

example_chat creates a DNS server at localhost. Currently only UDP implemented. 
TCP will arrive soon.

Experimental; use with caution.

Install
-------

# example_chat

    brew install swig
    git clone https://github.com/clowwindy/M2Crypto.git
    cd M2Crypto
    pip install .
    pip install example_chat

#### Windows:

Install M2Crypto (Google an M2Crypto Windows installer for your python version
 and install it. Might be complicated, need someone to write a help here).

    easy_install pip
    pip install example_chat

#### Debian / Ubuntu:

    apt-get install python-pip python-m2crypto
    pip install example_chat

#### CentOS:

    yum install m2crypto python-setuptools
    easy_install pip
    pip install example_chat

Usage
-----

Create a config file `/etc/example_chat.json` (or put it in other path).
Example:

    {
        "server":"my_server_ip",
        "server_port":8388,
        "local_address": "127.0.0.1",
        "password":"mypassword",
        "method":"aes-256-cfb",
        "dns":"8.8.8.8"
    }

Explanation of the fields:

| Name          | Explanation                                     |
| ------------- | ----------------------------------------------- |
| server        | the address your server listens                 |
| server_port   | server port                                     |
| local_address | the address your local listens                  |
| password      | password used for encryption                    |
| method        | encryption method, "aes-256-cfb" is recommended |
| dns           | DNS server to use                               |


Run `sudo ssdns -c /etc/example_chat.json` on your local machine.

Set your DNS to 127.0.0.1.

License
-------
MIT

Bugs and Issues
----------------
Please visit [Issue Tracker]

Mailing list: http://groups.google.com/group/shadowsocks

Also see [Troubleshooting]


[Build Status]:    https://img.shields.io/travis/clowwindy/example_chat/master.svg?style=flat
[Issue Tracker]:   https://github.com/clowwindy/example_chat/issues?state=open
[PyPI]:            https://pypi.python.org/pypi/example_chat
[PyPI version]:    https://img.shields.io/pypi/v/example_chat.svg?style=flat
[Shadowsocks]:     https://github.com/clowwindy/shadowsocks
[Travis CI]:       https://travis-ci.org/clowwindy/example_chat
[Troubleshooting]: https://github.com/clowwindy/shadowsocks/wiki/Troubleshooting
