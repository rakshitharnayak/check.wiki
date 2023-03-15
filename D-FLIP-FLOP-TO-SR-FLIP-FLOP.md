Step 1: Write the truth table of the required flip-flop

Here the required flip-flop is [SR flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#sr-set-reset-flip-flop)


![ST TRUTH drawio](https://user-images.githubusercontent.com/73732585/225291920-724631e8-9b74-42df-b2c9-61c4690232b5.png)


Step 2: Write the excitation table of the given flip-flop

In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop)



Step 3: The conversion table, which is a combination of truth table and excitation table, to implement a [SR flip-flop](https://en.wikipedia.org/wiki/Flip-flop_(electronics)) from [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop) is as follows

CONVERSIONTABLE drawio

Step 4: Find the Boolean expressions for the inputs of the given flip-flop In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is JK.

Therefore, write the Boolean expressions for J and K from the conversion table using K-Maps.

K-Map for J:

image

Expression for J would be

J=S

Now, K-Map for K:

image

Therefore, the expression for K would be

K=R

Step 5: Draw the circuit for implementing SR flip-flop from JK flip-flop For this, connect the J input of the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) (JK flip-flop) to S as obtained from the expression of J.

And connect the K input of the [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop) to R, as obtained from the expression of K.

Therefore, the circuit would be:

image