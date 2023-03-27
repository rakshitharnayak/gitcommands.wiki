
![rtl drawio](https://user-images.githubusercontent.com/73732585/227840646-8e29cdf0-ae8c-4cd1-b8b6-f29d1e10587c.png)


In the first step i.e., at S0 state it will read the data 

At S1 state, contents of R1 and R2 are added to register R5

At S2 state, contents of R5 and R3 are added and stored back to register R5

At S3 state, contents of R5 and R4 are added and stored into register R5

Then again register R5 is fed back to S0 state and then in this state, it will again freshly read the data and continues the process.


![timig clk drawio](https://user-images.githubusercontent.com/73732585/227845239-a7a9a6fc-215e-4a50-9861-030d33e8513f.png)


As you can see, S0 state reads the data at the first clock cycle, then in the second clock cycle S1 state operation takes, later in the 3rd and 4th clock cycle S2 and S3 state operation takes place respectively.


![rtl schematic drawio](https://user-images.githubusercontent.com/73732585/227847841-7c5bc519-b9de-4b8b-8f7e-87372aa300ff.png)

The controller will decide which select line to use.

![controller truth drawio](https://user-images.githubusercontent.com/73732585/227854731-f7c10c32-260b-4325-b83f-bd44c6710170.png)


Load signal(LD) is enable signal which is given to register, when LD is on then the register works.

At S0 state, all LD(load signal) is enabled except LD5, and the select signal doesn't matter. 

At S1 state, all 4 LD signals are zero, then LD5 is set and select S0 is enabled.

At S2 state, LD5 and S2 are enabled.

At S3 state, LD5 AND S1 are enabled.
