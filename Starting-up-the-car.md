NOTE: ** Do not run the car with the command `sudo ./carCtrl 3 1 1 0.6` It will likely crash the system (due to some stuff i was doing last night). Rather just test it with `./carCtrl 1` which will just execute the image processing algorithm. **

Connect Ethernet and power cable to car and computer

Use a SSH program to login to the following IP address `169.254.6.62` (username: pi  pass: vic)

all the necessary files will be found under  `~/homescripts/carCtrl/`


to compile go to `~/homescripts/carCtrl/build/` and type `cmake .. && make`

to run only the image processing algorithm type `./carCtrl 1`

to run the whole system and get the car moving type `sudo ./carCtrl 3 1 1 0.6`

to stop press `CTRL + c` 

car  will beep non-stop so type `stop` on the cmd to reset the servo.



If you want to just test the image processing algorithm and run it with `./carCtrl 1`  then you  will  want to start a python server so you can see the images you save.

Open a new SSH window with the same credentials and type `cd ~/homescripts && python -m SimpleHTTPServer 3000`

Now if you open a browser you can go to the URL `169.254.6.62:3000` and you will see all the images/files.

Use `imwrite('../../filename.png', mat)` to save an image. here the variable mat is a variable of the type Mat in OpenCV