The actual match making script is all here:\
plugins\rikki\heroeslounge\classes\matchmaking\Swiss.php

This is run by a cronjob\
TODO: what is the cronjob command exactly?

TODO: how to create a division/season/region, assign teams, and trigger match making to test this functionality

The actual matching uses a python library which does "max weight matching":\
plugins\rikki\heroeslounge\classes\matchmaking\matching.py
