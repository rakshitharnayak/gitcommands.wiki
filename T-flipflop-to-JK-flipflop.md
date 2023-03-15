
# T flipflop to JK flipflop 

**Step 1: Write the truth table of the required flip-flop**

Here the required flip-flop is [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop)


![JK TRUTH drawio](https://user-images.githubusercontent.com/73732585/225284603-ba871626-b83d-4eb7-91c8-b94f5baa07af.png)



**Step 2: Write the excitation table of the given flip-flop**

In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is [T flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop)

![EXC T drawio](https://user-images.githubusercontent.com/73732585/225277915-31041746-d297-4a1c-adf5-59e497238cea.png)


**Step 3: The conversion table, which is a combination of truth table and excitation table, to implement a [JK flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#jk-flip-flop) from [T flip-flop](hhttps://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop) is as follows**

![T TO JK EXC drawio](https://user-images.githubusercontent.com/73732585/225285094-94ec84d7-8d1f-463f-b3cf-35ab8441d406.png)






**Step 4: Find the Boolean expressions for the inputs of the given flip-flop**

In this case the given [flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#flip-flop) is T.


Therefore, write the Boolean expression for T from the conversion table using K-Maps.

K-Map for T:

![image](https://user-images.githubusercontent.com/73732585/225285211-f52f0e9c-66bf-424f-b5cc-32dfc735f8a6.png)


Expression for T would be

![image](https://user-images.githubusercontent.com/73732585/225285427-7fd9a011-8d7d-4b1c-8559-7ed1007ad642.png)


**Step 5: Draw the circuit for implementing JK flip-flop from T flip-flop**

For this, connect the input of the [T flip-flop](https://github.com/muneeb-mbytes/digitalDesignCourse/wiki/Latches,flipflops-and-counters#t-flip-flop) to the circuit of the Boolean expression for T.

Therefore, the circuit would be:


![image](https://user-images.githubusercontent.com/73732585/225285541-7e0a58de-8660-4179-a146-44a3b1ca3106.png)
