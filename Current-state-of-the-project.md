### What is the state?
As of now (commit *3c2f788*), the project has not been fully tested and not confirmed working. All of the smaller units (for example screen-drawing algorithms, I/O expander's sensor drivers, etc.) have been tested alone. 

### Why is it this way?
This is due to several hardware issues discovered late in the development. Another reason is Nuttx's GPIO driver for the MCU. I was not able to make it recognize all of the available GPIO pins and didn't have enough time to debug and/or patch this issue. Although I have no doubt this code this code works, it has not been tested in it's entirety. 

### What's next?
One of the first step is to get the code running on hardware. For the rest, have a look at the roadmap.