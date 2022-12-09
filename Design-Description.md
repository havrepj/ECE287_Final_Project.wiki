The overall design of this project consisted of three main parts. It consists of the linear-feedback shift register **(LFSR)**, the finite state machine **(FSM)**, and the **timer**. The development and the revision of these three components led to the creation of our project and the usability of our game.

The first part was the **LFSR**. This would enable us to generate a random number in order for a different light to appear each time the light was pressed. We wanted to do a random number generator instead of a preset pattern for replay-ability. In addition, we decided that this might be more challenging to create an LFSR than to create a set pattern. 

To create our **LFSR**, we needed to design a module with various components. The most unique feature we needed was a feedback wire in order to loop the wire back into the circuit to create a loop. With this loop, the feedback wire could be assigned to an XOR gate. This combination of a feedback loop with an XOR gate would generate our random number. This random number could then be fed into our main module and tell the system to light up an LED depending on what random number was generated. 

The second part of the project was the **FSM**. This was the largest and central part of our project. In this module, we needed to create a state diagram in order to complete all the steps needed to build the components of the game. This FSM would be the base of our entire game. 

The first part of the **FSM** is the module to tell the system to go to the next state. This is a simple module saying if the reset is on, then the state is in the START. If anything else happens, the system continues on to the next state. The second part of the **FSM** is the actual state diagram. This had to be designed in order to solve the problem. The state diagram we came up with is as follows. The START state would go into an GEN_NUM state where the random number would be received from the **LFSR**. The next state would be a WAIT state. This is where the system would wait for the user to press a button. If the user pressed the correct button, a point would be awarded. The system would the go into the HIT state and award the point. If the user pressed the wrong button or failed to press a button on time, a point would be taken away. In this case, the system would go into the MISS state and would take away a point. From either of these two states, the system would then go into the FINISHED state. From here, the system would the loop back to the GEN_NUM state and repeat. 

After this module was completed, the module to tell each state what to do was created. For example, the actual random number was taken. Another example is the point was added if they hit the button on time. These two modules correlated to each other in order to create the **FSM**. 

The last major part of the project was the **timer**. A timer was needed in order to keep track of how much time had passed. This was needed to know when a miss needed to be record if the user took too long to hit a button. This module was created and the instantiated to be passed into the **FSM**. This module had a variable SLOW_CLOCK which was the "counter". We then changed the value in the if statement to determine how long the timer would be before the next state would be initiated. When this time was reached, the SLOW_CLOCK was set equal to the DONE_CLOCK which initiated the next state and repeated the clock process. 

The combination of these three elements work together in order to create our game and function in the intended way. 

![Full State Machine Image](https://imgur.com/aVlVYRN)


Table of Contents
* [[Home]] 
* [[Project Overview]]
* [[Background]]
* [[Results]]
* [[Conclusions]]
* [[Video Demonstration]]
* [[Citations]]