## There are a few versions we made to test, we started with the original file.
****
### Filename original: oradio_controlV1_0.py
In this file we had the original working controller.

### Filename version 1.1: oradio_controlV1_1.py
#### Added and changed code:
- Added imported pandas.
- Added the class Interaction, with an object output data.
- We changed the switchOff function so it appended the data whenever the function was triggered.

### Filename version 1.2: oradio_controlV1_2.py
#### Added and changed code:
- Changed the structure of the class Interaction
- Added the function parseToCsv, to add the data to a csv file

### Filename version 1.3: oradio_controlV1_3.py
#### Added and changed code:
- Added to the on_enter_playPlayL(x) a data.append()
- Changed the switchOn function, to more clean statements
- Deleted check else statement in parseToCsv 

### Filename version 1.4: oradio_controlV1_4.py
#### Added and changed code:
- Changed switchcOn function
- Fixed logButton() to parse to csv file and make it the right data
- Added the prev variable

### Filename version 2.0: oradio_controlV2.py
#### Added and changed code:
- Everything out of the main loop, so it uses less capacity 
- Replaced some functions

### Filename version 3.0: oradio_controlV3.py
#### Added and changed code:
- Added the code to get data from volume button

