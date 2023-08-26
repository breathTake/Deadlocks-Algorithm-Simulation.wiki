# Start Dialogue
There are two selections in the start dialogue that need to be made:

### Algorithm selection:
Select the algorithm to prevent a deadlock. If you don't want to prevent deadlocks just select none of the algorithms for the default simulation

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/68a21020-8c1b-44a1-9262-af1ddc9a75ae)

### Resource-count selection:
Select how many of a resource type are available (also influences how many resources the processes will need)

![image](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/104220135/130da475-099b-4e1b-be44-ee33829b43ce)

# MainWindow

## 1. Control Panel & Time Stamps

Here you can find:
- how long the algorithm is already running
- the currently used algorithm to prevent a deadlock 
- a log-output field where you can see which process acquires how much of a resource
- the start, stop and restart button
  
![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/4b2dccde-f576-4779-9215-cd06f4cfda1e)

## 2. Availability Panel
This panel has many functionalities:
1. The green colour indicates, that the resource is being used by at least one process
2. The numbers (e.g. 0/1) show how many of the given resources are being used right now ( 1/1 Printer used)
3. Processes that use some of the resources at the moment, are listed inside the white label bar

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/a5d283dc-ad7b-4d0c-b878-b96e73c0267b)

## 3. Requirements
- On the left side of the matrix are the processes.
- The Top shows different Resources: Printer, CD...
-> The numbers inside the matrix: **The needed count of resources a process needs to work with**.

During the Simulation, you will notice, that the numbers are shrinking. The matrix only shows the **still** needed resources and subtracts the already acquired ones.

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/8cd822e7-2b06-462f-ac5f-a103aba8122a)

This is based on the requirements matrix given in the Book by A. Tanenbaum:

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/62e977b7-1937-4b2d-b95b-677c4395f5ea)


## 4. Occupation
The Occupation matrix shows which **process** has which **resources** and how **many** of them are occupied right now.

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/b5d36f39-1762-4ecb-af20-9b9324dcfff4)

This is based on the occupation matrix given in the Book by A. Tanenbaum:

![image](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/104220135/87310fba-8d58-4776-99ac-2eeb609995f1)


## 5. Explanation
This section explains the currently selected algorithm (default) and the general function of the simulation (arrow button to right).

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/2f9f583f-e870-4e7e-922c-ca3c42127837)

# End Dialogue
Show statistics like the time the simulation took, the overall used resources and the time average time for processing a resource per process

![grafik](https://github.com/breathTake/Deadlocks-Algorithm-Simulation/assets/139620347/fce150c0-7efd-4bc1-b4a9-ed71433f844f)
