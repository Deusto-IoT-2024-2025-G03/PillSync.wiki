The most essential part of this project is the software that runs on the Raspberry Pi: the frontend.

It is quite a simple program to follow as it fetches the events that belong to the host machine (identified by the SHA-3 224 hash of the username and mac address of the network interface that the program is using), discards the nonvalid ones (they are validated using JSON schemas that have been retrieved from the server) and runs them accordingly to their schedule and properties.

## Structure

You will find the project in the apps/api directory.

It is structured as a package named "pillsync", which mainly contains the program (*main.py*) and four packages:
- *api*: API-related features like JSON schema validation, resource fetching and sending requests.
- *event*: features and types that have to do with the events fetched from the API like scheduling, managing them and type annotations.
- *host*: host identification-related features.
- *hw*: utilities that enable interaction with the hardware modules.
  - *buzzer.py*: methods for managing the buzzer so that it can play melodies along their corresponding beats.
  - *lcd.py*: methods for displaying both the contents and sender of each of the messages in the events.
  - *led.py*: methods for managing LED-related actions, which are the first ones to be dispatched since the user needs to notify the system that they want to start completing the event by pushing the button that, in turn, deactivates the LED diode in order to reproduce the melodies in the buzzer. 
  - *servo.py*: methods for rotating the analog servo so that it can dispense the right drug depending on the day of the week (and indicate which one it is).
- *sys*: environment variable loading.

## Requirements

- A Python 3 interpreter. We have tested the program with CPython (the standard Python implementation) 3.12.
- *virtualenv* for creating virtual environments for Python.
- A *systemd*-based system like Raspberry Pi OS.
- Embedded programming-related libraries: *python3-mraa*, *python3-upm*, *libbmi088* and *libbma456*.

## How to run

- Create a .env file which contains a variable called "API_URL" containing the whereabouts of the API (its URL, duh). 

### As a service

- Enable the *pillsync.service* *systemd* unit and PIllSync *should* run on TTY2 at startup.
```shell
systemctl --user enable pillsync.service
```

### Standalone

- Create a virtual environment:
```shell
virtualenv -p python3 env
```

- Install the *pillsync* package:
```shell
pip install -e .
```

- Install the dependencies:
```
pip install -r requirements.txt
```

- Run the program:
```shell
python3 main.py
```

## Creating events

If you do not want to mess with the database, you can create events by adding them to an event.json file in the app folder.