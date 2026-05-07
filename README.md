# SemaphoresDining Philosophers Problem Using Semaphores
Overview

This project was created to solve the classic Dining Philosophers synchronization problem using multithreading and semaphores in C. The program simulates five philosophers who alternate between thinking and eating while sharing limited resources (chopsticks).

The project demonstrates:

Thread synchronization
Deadlock prevention
Semaphore usage
Concurrent programming concepts
Resource sharing in operating systems
Technologies Used
C Programming
POSIX Threads (pthread)
POSIX Semaphores (semaphore.h)
Multithreading
Concurrency Control
Problem Description

The Dining Philosophers problem is a classical synchronization problem in computer science that models multiple processes competing for shared resources.

In this simulation:

Five philosophers sit around a table
A chopstick is placed between each philosopher
A philosopher must acquire two chopsticks to eat
Philosophers alternate between thinking and eating

Without proper synchronization, the system can enter a deadlock state where every philosopher holds one chopstick and waits forever for the second.

Features
Multithreaded Philosophers
Each philosopher runs as an independent thread
Threads continuously alternate between thinking and eating states
Semaphore-Based Synchronization
Each chopstick is represented by a semaphore
A shared semaphore limits resource acquisition to prevent deadlock
Deadlock Prevention

The program prevents deadlock by using an additional semaphore (m) initialized to N - 1.

This ensures:

No more than four philosophers attempt to pick up chopsticks simultaneously
Circular waiting conditions are avoided
Random Delays

Randomized delays simulate realistic philosopher behavior and thread scheduling.

Program Structure
Component	Purpose
philosopher()	Main thread function for philosopher behavior
delay()	Simulates thinking and eating time
chopsticks[]	Array of semaphores representing chopsticks
m	Semaphore used to prevent deadlock
pthread_create()	Creates philosopher threads
Synchronization Logic
Chopstick Semaphores

Each chopstick is initialized with:

sem_init(&chopsticks[i], 0, 1);

A value of:

1 means the chopstick is available
0 means the chopstick is in use
Deadlock Prevention Semaphore

The semaphore m is initialized as:

sem_init(&m, 0, N - 1);

This allows only four philosophers to compete for chopsticks at the same time, preventing circular waiting and deadlock.

Philosopher Workflow

Each philosopher repeatedly:

Thinks
Attempts to acquire permission using semaphore m
Picks up the right chopstick
Picks up the left chopstick
Eats
Releases both chopsticks
Releases semaphore m
Running the Program
Compile
gcc dining_philosophers.c -pthread -o dining_philosophers
Run
./dining_philosophers
Educational Purpose

This project was designed to demonstrate:

Operating system synchronization concepts
Deadlock prevention techniques
Semaphore operations (sem_wait and sem_post)
Thread management using POSIX threads
Shared resource coordination
Output

The program outputs philosopher actions such as:

Thinking
Becoming hungry
Picking up chopsticks
Eating
Releasing chopsticks

This allows users to observe thread interaction and synchronization behavior in real time.

Disclaimer

This project was created for educational and academic purposes to demonstrate concurrency control and synchronization techniques in operating systems.