10/26/15 3:49pm : changed some formatting in the pseudo code for the light sensor so it didn't go off my screen

3:58pm : i changed the wiki to tell people to include a date

11/9/15 3:12pm: i uploaded the incomplete code for the color difference

3:42pm: added some variables for red, blue, and green. the plan is to check for a large 
blue value or a large red value in an if else statement

3:50pm: changed the variables to float variables 

11/11/15 7:52am: added an incomplete if else statement 

3:06pm: added an opmode variable, added missing semicolons, added code to check the color values

3:20pm: i added the opmode functions, i also decided the if else statements should go in the
opmode functions, i added an if else statement to the main code to take the opmode
and make a decision about which function to call

11/12/15 3:36pm: i changed the string for the opmode check code to BLUE and RED so not to 
conflict with the color variables blue and red

3:45pm: i added a piece of code from the adafruit example that i think is necessary
for the light sensor to work. the code is for the led channel 

3:48pm i added a missing semicolon for the led channel code

11/16/15 3:24pm: made Opmode variable a global variable, we may have to change it to call Opmode 
instead of create it so other files can use it

3:45pm: moved red_button and blue_button to before the main code. changed the functions to accept
arguments 

11/19/15 3:34pm: added init function and motor variables

3:43pm: removed String color in the color function declaration

3:50pm: added code to import motor control 

11/21/15: 9:15am: added " final double TREAD_MOTOR_PWR = 0.5; "to motor control variable 
declaration code

11/23/15 3:54pm changed things on the Opmode variable and added motor control code