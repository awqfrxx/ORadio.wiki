## There are a few versions we made to test, we started with the original file.
****
### Filename original: oradio_controlV1_0.py
In this file we had the original working controller.

### Filename first test version: oradio_controlV1_1.py
#### Added and changed code:
- Added imported pandas.
- Added the class Interaction, with an object output data.
- We changed the switchOff function so it appended the data whenever the function was triggered.

### Filename first test version: oradio_controlV1_2.py
#### Added and changed code:
- Changed the structure of the class Interaction
- Added the function parseToCsv, to add the data to a csv file

### Filename first test version: oradio_controlV1_3.py
#### Added and changed code:
- Added to the on_enter_playPlayL(x) a data.append()
- Changed the switchOn function, to more clean statements
- Deleted check else statement in parseToCsv 

### Filename first test version: oradio_controlV1_4.py
#### Added and changed code:
- Changed switchcOn function
- Fixed logButton() to parse to csv file and make it the right data 
