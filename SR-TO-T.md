**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is T flip-flop


![T TRUTH TABLE drawio](https://user-images.githubusercontent.com/73732585/225346969-8e22a557-e4cd-4c68-bb32-f5e89a4ccb06.png)



**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop)
is [SR flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#d-flip-flop-data-flip-flop)

![EXCI SR drawio](https://user-images.githubusercontent.com/73732585/225339045-2a12f5ba-3883-421d-b158-f34782453e54.png)


**Step 3: The conversion table, which is a combination of the truth table and excitation table**
 
To implement a T flip-flop from SR flip-flop is as follows

![SR TO JK drawio](https://user-images.githubusercontent.com/73732585/225339685-b5cb1739-257e-44a2-adb8-737e13ac41ce.png)


**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**

In this case, the given flip-flop is SR.

Therefore, write the Boolean expressions for S AND R from the conversion table using K-Map.

K-Map for S:

![image](https://user-images.githubusercontent.com/73732585/225347493-19986875-c552-4f1c-89e3-25be335651db.png)


Expression for S would be

![EXPRESSION FOR S (T) drawio](https://user-images.githubusercontent.com/73732585/225348335-b908ceeb-17ac-45ba-89b1-8e6b93c6ef2b.png)


K-Map for R:

![image](https://user-images.githubusercontent.com/73732585/225347581-b5773801-b712-4f42-b4c0-7a9cc12a810a.png)


Expression for R would be

![EXPRESSION FOR R (T) drawio](https://user-images.githubusercontent.com/73732585/225348376-6215e1c6-3b61-47b0-8817-fc2a7c80f14d.png)


**Step 5: Draw the circuit for implementing T flip-flop from SR flip-flop**

![image](https://user-images.githubusercontent.com/73732585/225348457-77872097-2e76-4afd-9f17-355e0c6e4260.png)
