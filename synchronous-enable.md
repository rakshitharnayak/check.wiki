
![types latch drawio](https://user-images.githubusercontent.com/73732585/226532351-08ded352-43e4-4aa7-a2f7-4bc6a32450e8.png)


|**Sr.no**| **topics**                             | 
|:--------|:-----------------------------------------------|
1|[Latch with enable](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#latches)| 
2|[Latch without enable](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/FlipFlop) | 


The enable signal can be synchronous and Asynchronous as well.
A synchronous signal is periodic in nature, its duty cycle need not always be 50%,  but typical Digital ICs nowadays try to maintain the Duty cycle as close as possible to 50 %. The main reason for this practice is the existing Half-cycle paths. If you have Rise to Fall edge or fall to rise edge paths, the duty cycle needs to be close to 50 percent. As lesser the duty cycle, lesser that time is available for that data to flow from one register to other.

An asynchronous signal is not periodic in nature. It doesn't have any pattern. 

Example: Keyboard

|**Sr.no**| **topics**                             | 
|:--------|:-----------------------------------------------|
1|[Latch with Asynchronous enable](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#latches)| 
2|[Latch with Synchronous enable](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/FlipFlop) | 


Let's learn different types of latches with Synchronous enable 

# Gated S-R latch

A gated SR latch (or clocked SR Latch) can only change its output state when there is an enabling signal along with required inputs. For this reason it is also known as a synchronous SR latch. Conversely, latches that can change its state instantaneously on the application of its required inputs conditions are known as asynchronous latches.

That means the inputs can only act upon when the latch is enabled otherwise there will be no change in output state even required inputs are applied. In other words, the latch is active when ENABLE signal is HIGH and it is inactive when ENABLE signal is LOW. This HIGH LOW enable signal is applied to the gated latch in the form of clocked pulses.

So, gated S-R latch is also called clocked S-R Flip flop or synchronous S-R latch.Since this latch responds to the applied inputs only when the level of the clock pulse is high, this type of flip-flop is also called level triggered [flip flop](https://www.electrical4u.com/latches-and-flip-flops/). The logical circuit of a Gated SR Latch or Clocked SR Flip-Flop and truth table are shown below.

![Screenshot 2023-03-13 103417](https://user-images.githubusercontent.com/92175857/224615045-8542babb-817e-46c1-9562-b42edd1ac582.png)

A Gated SR Latch is a special type of SR Latch having three inputs, i.e., Set, Reset, and Enable. The enable input must be active for the SET and RESET inputs to be effective.

The ENABLE input of gated SR Latch enables the operation of the SET and RESET inputs.This ENABLE input connects with a switch.

The Set-Reset inputs are enabled when this switch is on. Otherwise, all the changes are ignored in the set and reset inputs.
Timing Diagram:



# Gated D Latch
 
The output of the latch is the same as the input passed to the Data input when the ENABLE input is set to 1. At that time, the latch is open, and the path is transparent from input to output.
If the ENABLE input is set to 0, the D latch's output is the last value of the latch, i.e., independent from the input D, and the latch is closed.

Block Diagram:

![D SYNCblock diagram drawio](https://user-images.githubusercontent.com/73732585/226528776-354f8796-4865-4ac4-ab5d-8cd8ff47ad45.png)


Circuit diagram:

![D SYNCTRUTHTABLE drawio](https://user-images.githubusercontent.com/73732585/226526862-b0224a17-f284-495d-9bd6-cd0825adb7b8.png)


Truth table:

![D SYNC TRUTH drawio](https://user-images.githubusercontent.com/73732585/226527198-16c97d36-bb72-4cba-932d-fbc652873fa5.png)


Working:

![d case1 d_0 png](https://user-images.githubusercontent.com/73732585/226527393-299d6d75-786e-4c1a-a277-88185b183e4d.png)


![case2 d_1](https://user-images.githubusercontent.com/73732585/226527477-c3a9b6c2-525f-4b63-8566-5e529e931cbc.png)



Timing diagram:


# Gated J-K Latch

The Latches in which the output is fed back to the input is known as a J-K latch. The condition of the state under ambiguous has been eliminated in this circuit. When both the inputs J and K are HIGH the output states get toggled. It is similar to the basic S-R gate. The only difference is the feedback path application.

Block Diagram:
 
![JK SYNCblock diagram drawio](https://user-images.githubusercontent.com/73732585/226528518-091046d4-31a8-4d9b-aaeb-b39e8f3254c3.png)

Circuit diagram:

![WhatsApp Image 2023-03-21 at 10 52 38 AM](https://user-images.githubusercontent.com/73732585/226525175-b0e2c8dc-b3fd-4ed6-a282-f5f702ab77ed.jpeg)


Truth table:

![JK TRUTH drawio](https://user-images.githubusercontent.com/73732585/226525987-1e2eab0a-0d04-454e-8e61-53d077721a6a.png)


Working:

![jkff drawio](https://user-images.githubusercontent.com/73732585/226525233-4159a178-aa50-4b68-b083-6a8e263bfdef.png)

![Untitled Diagram drawio](https://user-images.githubusercontent.com/73732585/226526063-cfc7cb16-0154-43db-803e-879596b52422.png)

Timing diagram of Jk Latch


# Gated T latch

The JK latch inputs are shorted to create the T latch. The T latch’s output switches on and off when the input is set to 1 or high.When the input of T is 0 then the output will retain the same (no change).

Block Diagram:

![t block diagram drawio](https://user-images.githubusercontent.com/73732585/226528645-9b86395f-4bd0-4eb4-a44b-adba677f5622.png)


Circuit diagram:

![WhatsApp Image 2023-03-21 at 10 51 17 AM](https://user-images.githubusercontent.com/73732585/226527706-aef2536c-e44c-4323-be3f-dad289f95012.jpeg)


Truth table:

![T drawio](https://user-images.githubusercontent.com/73732585/226527632-50153b51-0645-4144-aed0-81f26f6b06f0.png)

Timing Diagram:


