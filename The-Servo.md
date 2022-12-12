## The rise and fall of my servo adventure

To open and close the door I will use a servo. This servo rotates between 0 deg and 90 deg, where 0 is open and 90 holds the door shut. This works perfectly and gives the machine a nice sound when opening the door. But during the testing moment one of the teacher gave the feedback that this 1 dollar servo uses weak plastic gears and will not be able last until the end of the exposition. He opted me to change it for a more expensive servo with metal gears. This was a valid point but I did not believe it as the servo only had to do a maximum of 2 cycles x 5 bottles x 100 people x 30 days = 30 000 in total. So I went to the internet for some research. But could not find convincing evidence to support his claim. Also, the reason of most failures seemed to be the potentiometer not the gears. And therefor I was to create a setup which would prove the servos to last for at least 30 000 cycles. I created a stress test and started turning the servo back and forth every second. It only took 5 minutes for me to learn that the teacher was right and these servos are very unpredictable. There was noting visibly wrong but It could not detect at what angle it was and therefor turned to and stopped at around 50 deg.

## The solution

I could buy a better servo but there was something better. I chose the servo because I was cheap not because I want to control the position accurately. So I could search for alternatives. In theory every motor would work as long as there was a physical start and end blocking element. But every motor I had, favored rmp over torqe except a cheap 2 euro stepper motor I had lying around. And that is how it became the new way of opening the door.

## The execution
Using the help of https://docs.arduino.cc/learn/electronics/servo-motors I could test the stepper motor. It appeared to be working so I used some glue removal to swap out the servo and screw the stepper motor to a pice of wood and glue it in place.
