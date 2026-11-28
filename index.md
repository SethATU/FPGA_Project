---
layout: home
title: FPGA VGA Driver Project
tags: fpga vga verilog
categories: demo
---  

<style>
img { max-width: 100%; height: auto; }
.bordered { border: 3px solid #000; box-sizing: border-box; }
</style>

For my FPGA project I built a looping snippet of Tetris that runs on a Basys3 board and displays over VGA  
A cyan (I) block slides across the top, rotates then drops down into a gap, completes a line and the line is cleared so the blocks above fall down one row  
This was my first time working with Verilog, so there was a lot of trial and error before the final project worked 

## **VGA Design**  
### **Project Setup**  
The project was created in Vivado for the Basys3's Artix-7 FPGA, using Verilog as the coding language and the Vivado Simulator for simulation  
The top module is VGATop which connects three blocks:
- A clock that generates the pixel clock from the board's 100 MHz oscillator
- VGASync which produces the VGA timing signals and the color module 
- ColourStripes which decides the colour of each pixel  
The Basys3_Master constraints file maps the designs ports to the boards clock, reset and VGA connector pins  
Testbench in the simulation sources drives VGASync and ColourStripes the design flow was:
- write the Verilog, simulate, synthesise, implement, generate the bitstream and program the board  

### **Project Summarie**
Project Summary
<img width="1639" height="734" alt="image" src="https://github.com/user-attachments/assets/52ec145f-11b5-48cb-8c58-db4206ac2a59" />  

Project Sources  
<img width="491" height="491" alt="image" src="https://github.com/user-attachments/assets/3330f4c9-95a4-47da-aa63-aac1741cebe1" />

### **Template Code**
A VGA monitor draws its picture one pixel at a time, left to right and top to bottom  
Two sync signals (hsync and vsync) tell the monitor when to start a new line and a new frame  
The colour of each pixel is sent as red, green and blue The Basys3 provides 4 bits per color which gives 12 bit color   
  
In the template VGASync counts through the pixels of each line and the lines of each frame producing the sync pulses along with the row and col of the pixel currently being drawn    
The color module then only has to what color should the pixel at (col, row) be   
Its registered on the clock edge and sent to the red, green and blue outputs  

I was given two examples to work from 
- ColourCycle is a state machine (BLACK, RED, YELLOW, GREEN, CYAN, BLUE, MAGENTA, WHITE) with a counter, each time the counter reaches COUNT_TO the next state is selected, so the whole screen changes colour
- ColourStripes has no states, it compares col against ranges 80 pixels wide and picks a color for each range, giving vertical stripes


ColourCycle Example  
<img width="702" height="525" alt="image" src="https://github.com/user-attachments/assets/5e8a3069-d70f-4a3b-a25e-4b4db0e78ee3" />

ColourStripes Example  
<img width="540" height="559" alt="image" src="https://github.com/user-attachments/assets/25054a61-544a-48e8-880e-c8910add1f4b" />

### **Simulation**
Before putting the design on the board I tested it on the computer using the Vivado Simulator  
The Testbench is a small file that acts like a fake board it creates a clock signal, reset and then lets VGASync and ColourStripes run so their signals can be watched changing over time  
What the simulation checks is that the VGA signals behave the way a monitor expects  
The column counter counts across the screen one pixel at a time and when it reaches the end of a line the row counter goes up by one like a monitor drawing the picture line by line  
The sync signals pulse at regular times and the colour outputs change at each stripe boarder which is every 80 pixels across  
  
### **Synthesis**
Synthesis turns the Verilog into a netlist of FPGA primitives implementation then routes that netlist on the Artix-7, and then a bitstream is written to program the board  
The schematic below shows the top level structure of the design the clocking wizard at the top left  
VGASync and the colour module as the two large blocks and the sync outputs and 4 bit red, green and blue outputs on the right  

Schematic  
<img width="698" height="343" alt="image" src="https://github.com/user-attachments/assets/8da202f0-0403-4054-a7fb-e595ef4aeeba" />
  
### **Demonstration**
The unmodified template simulated using claude AI as I lost the IRL image  
<img width="2720" height="1960" alt="image" src="https://github.com/user-attachments/assets/c51943af-2221-4b9c-8b21-cd9fe0267409" />
  
## **My VGA Design Edit**
For my own design I wanted to do more than change a few stripe colours so I decided to recreate a small moving snippet of Tetris  
A cyan (I) block moves across the top of the board, rotates and then drops down the right side into the gap that completes a row  
The completed row flashes white is then cleared and every block above it falls down one row and then the animation loops  
I scripted this one sequence with a state machine  
The playing field is 400x480 pixels in the centre of the 640x480 screen made up of 40x40 pixels, 10 columns by 12 rows  
Dark blue bars fill the left and right edges  
  
### **Code Adaptation**
I took inspiration from both examples and combined the logic of ColourStripes with the states of ColourCycle  
First I experimented with the stripes code to get a static image of all the blocks lined up then added the ColourCycle states to make one block move  
The module keeps the same parameters as the examples and adds a 5 bit state and a 12 bit palette of colors  
  
Project peramiters 
<img width="1354" height="284" alt="image" src="https://github.com/user-attachments/assets/8cb247f9-2432-4458-819a-573a09ced113" />

The state register resets to S00 and a counter counts up to COUNT_TO and wraps to 0  
Every time it wraps the state machine moves on one step and with COUNT_TO each step lasts long enough to watch  

States and Counters  
<img width="297" height="353" alt="image" src="https://github.com/user-attachments/assets/4fad6eb6-df2f-4e57-8cb5-92c69d7a94e2" />

Each block is just a set of rectangles and my first attempt wrote out every rectangle test in full inside every state  
After a few states I was already at 400+ lines and only halfway through so I looked for a better way to create the pieces   
The answer was a function piece() returns 1 when the current pixel is inside a rectangles x0 to x1 and y0 to y1  
Only the (I) block changes between states because every other block is static so the static blocks are written once and only the moving blocks four coordinates change per state   
This cut the code from about 500 lines to about 150  

Function setup  
<img width="509" height="99" alt="image" src="https://github.com/user-attachments/assets/4ee26ff1-6920-450e-a52e-a17c9b683e9f" />

The static blocks are drawn with a chain of if statements where later statements override earlier ones  
The black background is created first then the border bars then each static block and then moving block on top   
The static blocks are tested against srow rather than row which is how the row removal works  

Static Blocks  
<img width="691" height="376" alt="image" src="https://github.com/user-attachments/assets/072eca2e-960b-4e10-98a3-56d132766244" />

The moving block's position comes from a case statment block that sets x0, x1, y0 and y1 for each state and moves to the next state when count == COUNT_TO

Moving Bloack  
<img width="848" height="449" alt="image" src="https://github.com/user-attachments/assets/c4ff2920-1826-4b04-b6bf-08b83ddd4ae4" />

To make the blocks fall after the line is cleared I did not need to remake any blocks 
srow is normally the same as row but in state S18 every pixel above the cleared row looks up the color from 40 pixels higher so the whole stack is drawn one cell down

Row Removal  
<img width="282" height="107" alt="image" src="https://github.com/user-attachments/assets/844250d9-dabc-4ab9-b783-e1749bbd756f" />

Lasty the 12 bit color is split into red (bits 11:8), green (7:4) and blue (3:0) and registered on the clock edge before being assigned to the output wires  
Registering the outputs keeps the color signals changing cleanly with the clock  

Color Register  
<img width="297" height="345" alt="image" src="https://github.com/user-attachments/assets/d8f26cd2-19fa-43d2-aa47-ff566329cd90" />

Bellow is snippit on the static version 1 of the project and the first State version2 of the project 

ProjectFile V1  
<img width="626" height="457" alt="image" src="https://github.com/user-attachments/assets/f20292dc-e507-49fc-9ff7-7839295e80ed" />

ProjectFile V2  
<img width="698" height="172" alt="image" src="https://github.com/user-attachments/assets/2caaabe1-9175-4bee-b829-11f65a24e1c1" />
<img width="711" height="611" alt="image" src="https://github.com/user-attachments/assets/e058aaa3-5e00-4770-b58d-067d8c40c199" />
<img width="678" height="135" alt="image" src="https://github.com/user-attachments/assets/1309466a-83f3-4aad-855c-11bdd48e6073" />

### **Simulation**
I didn't save a simulation waveform for my design so I don't have a simulation image to show here  
However a simulation would use the Testbench and it would be used to check that the state machine steps through S00 to S18 order and then goes back to S00 and that the moving blocks position changes at each step  
Instead I tested my design by running it straight on the board  
There are no buttons and the animation plays by itself so the state machine can be watched working on the monitor  
The photo below is a real photo of the board and shows the completed row flashing white which is state S16 so the state machine has stepped through all the states before it  

State 16  
<img width="4000" height="3000" alt="Tetris2" src="https://github.com/user-attachments/assets/f63248b1-c98c-498e-99ef-622dc51796ef" />

### **Synthesis**
Synthesis completed and implementation completed and wrote the bitstream  
The schematic is far busier than the templates because every piece() call becomes a set of comparators and the color selection becomes a long chain of multiplexers and there are extra registers for the state and the counter

Code Schematic  
<img width="938" height="292" alt="image" src="https://github.com/user-attachments/assets/05a4db2f-4878-46d4-bf2b-64a363a9ac55" />

Even so the device view shows the design only uses a small corner of the Artix 7

Ilabirated Design  
<img width="382" height="501" alt="image" src="https://github.com/user-attachments/assets/c28b6202-7b3e-43c6-8130-10f40939345e" />

### **Demonstration**
The finished design running on the Board shows the (I) block coming down the right hand column then the completed line flashing white and then the line cleared with the stack dropped down one row  
  
Image 1  
<img width="4000" height="3000" alt="image" src="https://github.com/user-attachments/assets/fc8e155a-93a0-4386-b95b-ce52084bb6b1" />

Image 2  
<img width="4000" height="3000" alt="Tetris2" src="https://github.com/user-attachments/assets/f63248b1-c98c-498e-99ef-622dc51796ef" />

Image 3  
<img width="4000" height="3000" alt="image" src="https://github.com/user-attachments/assets/1c4d68af-56ba-4c91-9448-7ed59e1bd4fe" />
