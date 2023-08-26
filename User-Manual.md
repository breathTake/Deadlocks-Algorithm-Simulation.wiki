At first, you have the starting window to choose the Algorithm and the number of resources.
![image](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/104220135/130da475-099b-4e1b-be44-ee33829b43ce)

The Main-GUI is separated into four different parts, each necessary for the general understanding of deadlocks.

### 1. Control Panel & Time Stamps

Here you can find:
- how long the algorithm is already running
- the currently used algorithm to prevent a deadlock 
- a log-output field where you can see which process acquires how much of a resource
- the start, stop and restart button
  
![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/8cb1a1de-0e7d-4645-b418-07099de3757c)

### 2. Availability Panel
This panel has many functionalities:
1. The green colour indicates, that the resource is being used by at least one process
2. The numbers (e.g. 0/1) show how many of the given resources are being used right now ( 1/1 Printer used)
3. Processes that use some of the resources at the moment, are listed inside the white label bar

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/0831c468-f98f-4b5d-8086-756b76958c37)

### 3. Requirements
- On the left side of the matrix are the processes.
- The Top shows different Resources: Printer, CD...
-> The numbers inside the matrix: **The needed count of resources a process needs to work with**.

During the Simulation, you will notice, that the numbers are shrinking. The matrix only shows the **still** needed resources and subtracts the already acquired ones.

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/8cd822e7-2b06-462f-ac5f-a103aba8122a)

This is based on the requirements matrix given in the Book by A. Tanenbaum:

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/62e977b7-1937-4b2d-b95b-677c4395f5ea)


### 4. Occupation
The Occupation matrix shows which **process** has which **resources** and how **many** of them are occupied right now.

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/020f2d25-11cd-41c0-a5a8-00a946f06b78)

This is based on the occupation matrix given in the Book by A. Tanenbaum:

![image](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/104220135/87310fba-8d58-4776-99ac-2eeb609995f1)


### 5. Explanation
This section explains the currently selected algorithm (default) and the general function of the simulation (arrow button to right).

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/2f9f583f-e870-4e7e-922c-ca3c42127837)
