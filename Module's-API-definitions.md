# Module's API definitions #

All modules communicate with the kernel by strictly defined API. All modules are executed as separate processes and therefore interprocess communication is needed. In this project we have decided to use the [ZeroMQ](http://zeromq.org/) library to provide this communication. All transfered messages are the [JSON](http://www.ecma-international.org/publications/files/ECMA-ST/ECMA-404.pdf) format.

### Standard request: kernel -> module ###
    {
        "config":
            {...},
        "data":
            {...},
        "timestamp": "2016-01-21 21:21:21"
    }

### Standard reply: module -> kernel ###
    {
        "config":
            {
                "state": "accepted"/"failed"
            },
        "data":
            {...},
        "timestamp": "2016-01-21 21:21:21"
    }