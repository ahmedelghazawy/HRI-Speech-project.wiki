# Running the program

In order to run the speech module, you should make sure you have a stable internet connection, then open up a terminal and enter the following commands

__Using a virtual environment__ <br>
To run your virtual environment, enter `source [environment name]/bin/activate`

Start your program by entering `python speech.py` into your terminal, then the program will startup. After that, it should ask you to speak.

To activate the robot, you need to say 
>  Hey Tiago

If the robot understands the command, you ask it to perform the operation you would like. However, bear in mind that since it's a service robot, it has specific purposes; implying only certain commands would be understood. If the robot understands your command, it'll prompt you for confirmation by checking it understood the command correctly, to which you can reply by yes or no.
However, if the robot does not understand the command, then it'll ask you to try again.

After performing the previous, the program will start over completely, where you can either go over the same process again , or stop it by saying
> Stop listening

__Deactivating virtual environment__

In case you used a virtual environment to run the program, you can either close the terminal shell window, or type in `deactivate` to terminate the virtual environment. 