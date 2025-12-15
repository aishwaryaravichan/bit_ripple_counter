AIM:

To implement 4 Bit Ripple Counter using verilog and validating their functionality using their functional tables

SOFTWARE REQUIRED:

Quartus prime

THEORY

4 Bit Ripple Counter

A binary ripple counter consists of a series connection of complementing flip-flops (T or JK type), with the output of each flip-flop connected to the Clock Pulse input of the next higher-order flip-flop. The flip-flop holding the least significant bit receives the incoming count pulses. The diagram of a 4-bit binary ripple counter is shown in Fig. below.

<img width="602" height="320" alt="image" src="https://github.com/user-attachments/assets/2bc42e46-e240-4fe7-979a-75eaf3eebaf5" />


In timing diagram Q0 is changing as soon as the negative edge of clock pulse is encountered, Q1 is changing when negative edge of Q0 is encountered(because Q0 is like clock pulse for second flip flop) and so on.

<img width="356" height="271" alt="image" src="https://github.com/user-attachments/assets/233f964c-07c0-4609-b85e-eee486f6471f" />


<img width="254" height="198" alt="image" src="https://github.com/user-attachments/assets/4a7a859e-194e-4a26-99b5-602445e9d8a4" />


Procedure

/* write all the steps invloved */

PROGRAM

/* Program for 4 Bit Ripple Counter and verify its truth table in quartus using Verilog programming.

Developed by:R.AISHWARYA
RegisterNumber: 25017062

RTL LOGIC FOR 4 Bit Ripple Counter

TIMING DIGRAMS FOR 4 Bit Ripple Counter

RESULTS
