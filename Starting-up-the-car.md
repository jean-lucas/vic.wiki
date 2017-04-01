Connect Ethernet and power cable to car and computer

Use a SSH program to login to the following IP address 169.254.6.62 (username: pi  pass: vic)

all the necessary files will be found under  ~/homescripts/carCtrl/


to compile go to ~/homescripts/carCtrl/build/ and type `cmake .. && make`

to run only the image processing algorithm type `./carCtrl 1`

to run the whole system and get the car moving type `sudo ./carCtrl 3 1 1 0.6`

to stop press `CTRL + c` 

car  will beep non-stop so type `stop` on the cmd to reset the servo.