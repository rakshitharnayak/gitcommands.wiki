


![image](https://user-images.githubusercontent.com/73732585/229192953-efcfdcc8-f186-4f14-85d8-2e45d96dfa90.png)









The clock input is usually drawn with a triangular input. This flip-flop is a positive edge-triggered flip flop. This means that the flip flop changes output value only when the clock is at a positive edge (or rising clock edge). There is also a negative edge triggered flip flop, which changes on a negative clock edge (or falling clock edge).

Notes
The green switch is a on/off switch (similar to a room light switch). The red switch is a momentary switch (similar to a door bell switch - normally off).
Q0 is the previous state of Q and Q0 is the previous state of Q.
PR and CLR are asynchronous inputs - that is the output responds to these input immediately. They are active low inputs. Click on their respective green switches and observe.
PR presets the output to 1 and CLR clears the output to 0.
Both PR and CLR cannot be low at the same time - the output is undefined.
With both PR and CLR set to high, click on D (green), CLK (red) and observe.
Q follows D on the rising edge of CLK only when both PR and CLR are high.
When CLK remains low (or high ie no clock transition), changing the D input does not affect the Q output (or Q equals to Q0, the previous state).
D is a synchronous input - ie the output changes only at the presence of clock edge (in this example a rising clock edge).
By setting both PR and CLR to high, it is identical to a basic D Flip Flop without these 2 control signals.






cases:

![d case1_3 async preset drawio](https://user-images.githubusercontent.com/73732585/229192490-5ff684ad-6461-483f-83d0-57418a397c07.png)




![ezgif com-video-to-gif (2)](https://user-images.githubusercontent.com/73732585/229191972-5c813fe2-39c2-48f4-ba3e-9b0f2e827fa4.gif)


timing diagram:

![d async preset td drawio](https://user-images.githubusercontent.com/73732585/229191425-211e4c92-f9bc-4220-bcf9-958d0f2bc9d8.png)

