To run the terminal, type:

    ant run

then, once the terminal has started up, use either 

    connectToHub("hub-address", 25105, 1000, "MyHubLogin", "MyHubPassword")

to connect to an insteon hub (only tested for "2014" hub), or use

    connectToSerial("/dev/insteon")

to use a serial port

## Using init.py

init.py is a custom initialization file that is run/imported on startup. Here you can define custom functions, devices, and automatically run stuff on startup.

### Automatically connecting on startup

To automatically connect on startup, see the comments in 

    init.py.example

### Defining devices



### Reloading python files (including init.py)

If you want to apply changes you've made to python files (init.py or any files in the python directory) without restarting the terminal, simply type

    reload