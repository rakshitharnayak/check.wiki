|**Sr.no**| **topics**                             | 
|:--------|:-----------------------------------------------|
1|[SR flip-flop to Jk flip-flop ](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#latches)| 
2|[SR flip-flop to D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) | 
3|[SR flip-flop to T flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/counters) | 
4|[JK flip-flop to SR flip-flop ](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#latches)| 
5|[JK flip-flop to D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) | 
6|[JK flip-flop to T flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/counters) | 
7|[D flip-flop to SR flip-flop ](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#latches)| 
8|[D flip-flop to JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) | 
9|[D flip-flop to T flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/counters) | 
10|[T flip-flop to SR flip-flop ](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#latches)| 
11|[T flip-flop to JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) | 
12|[T flip-flop to D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/counters) | 











**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [SR flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#sr-set-reset-flip-flop)


![ST TRUTH drawio](https://user-images.githubusercontent.com/73732585/225291920-724631e8-9b74-42df-b2c9-61c4690232b5.png)


**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop)
is [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop)

![EXCI D drawio](https://user-images.githubusercontent.com/73732585/225324871-6a3d4739-7b29-440d-af23-033e98a17410.png)


**Step 3: The conversion table, which is a combination of truth table and excitation table**
 
To implement a [SR flip-flop](https://en.wikipedia.org/wiki/Flip-flop_(electronics)) from [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop) is as follows

![D TO SR drawio](https://user-images.githubusercontent.com/73732585/225326166-c93a03de-4f5f-4d9b-841d-078ea05c25e5.png)


**Step 4: Find the Boolean expressions for the inputs of the given flip-flop **

In this case, the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is D.

Therefore, write the Boolean expressions for D from the conversion table using K-Map.

K-Map for D:

![image](https://user-images.githubusercontent.com/73732585/225326799-54994c90-f621-4b8a-9d77-0cc1474c3d20.png)

Expression for D would be

![EXPRESSION D TO SR drawio](https://user-images.githubusercontent.com/73732585/225328656-38afa69d-d6ae-4335-b887-196fdbce7272.png)




**Step 5: Draw the circuit for implementing SR flip-flop from D flip-flop **

For this, connect the D input of the [D flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop) to the circuit of the Boolean expression for D.


Therefore, the circuit would be:

![image](https://user-images.githubusercontent.com/73732585/225327774-670c4976-00f5-4ebb-8843-bf0f5ff66d9f.png)