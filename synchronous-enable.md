The enable signal can be synchronous and Asynchronous as well.
A synchronous signal is periodic in nature, its duty cycle need not always be 50%,  but typical Digital ICs nowadays try to maintain the Duty cycle as close as possible to 50 %. The main reason for this practice is the existing Half-cycle paths. If you have Rise to Fall edge or fall to rise edge paths, the duty cycle needs to be close to 50 percent. As lesser the duty cycle, lesser that time is available for that data to flow from one register to other.

An asynchronous signal is not periodic in nature. It doesn't have any pattern. 

Example: Keyboard

Let's learn different types of latches with Synchronous enable 

# Gated S-R latch

A gated SR latch (or clocked SR Latch) can only change its output state when there is an enabling signal along with required inputs. For this reason it is also known as a synchronous SR latch. Conversely, latches that can change its state instantaneously on the application of its required inputs conditions are known as asynchronous latches.

That means the inputs can only act upon when the latch is enabled otherwise there will be no change in output state even required inputs are applied. In other words, the latch is active when ENABLE signal is HIGH and it is inactive when ENABLE signal is LOW. This HIGH LOW enable signal is applied to the gated latch in the form of clocked pulses.

So, gated S-R latch is also called clocked S-R Flip flop or synchronous S-R latch.Since this latch responds to the applied inputs only when the level of the clock pulse is high, this type of flip-flop is also called level triggered [flip flop](https://www.electrical4u.com/latches-and-flip-flops/). The logical circuit of a Gated SR Latch or Clocked SR Flip-Flop and truth table are shown below.

![Screenshot 2023-03-13 103417](https://user-images.githubusercontent.com/92175857/224615045-8542babb-817e-46c1-9562-b42edd1ac582.png)

A Gated SR Latch is a special type of SR Latch having three inputs, i.e., Set, Reset, and Enable. The enable input must be active for the SET and RESET inputs to be effective.

The ENABLE input of gated SR Latch enables the operation of the SET and RESET inputs.This ENABLE input connects with a switch.

The Set-Reset inputs are enabled when this switch is on. Otherwise, all the changes are ignored in the set and reset inputs.