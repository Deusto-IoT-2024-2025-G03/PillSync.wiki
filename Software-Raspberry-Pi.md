The essential part of this project is the Raspi software for running all the IoT devices.

For this onces we have made 4 different programs on Python.

For the Buzzer we have made de buzzer.py file. This file receive notes and beats, and with this two variables can reproduce the song you have introduce.

For the LCD bar we have made de lcd.py file. This file receive messages and sender, so it can display them in the lcd screen, for this we have use the grove packages from github

For the servo motor we have made de sero.py file. This file receive a number indicating the day of the week, so it can move to the right position.

For the led Button and the led RGB we have made de led.py file. This program is the first one that you execute that call the buzzer to advice the user that the event has trigger adn activate the led adn the button so the user can give feedback.