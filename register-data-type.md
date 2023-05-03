# Register data type

* A **register** is a data object that stores its value from one procedural assignment to the next. They are used only in functions and procedural blocks.

* A **register** is a variable that can hold any value

* Unlike a net that is continuously driven and cannot hold any value




![registerdatatype drawio](https://user-images.githubusercontent.com/73732585/235410348-db461405-bde5-45bc-94d8-66abd10bea16.png)


<html>
<body>
<!--StartFragment-->

type | explanation
-- | --
reg | unsigned variable of any bit size
integer | signed 32-bit variable, used for loop counting
real | double-precision floating point variable
time | unsigned 64-bit variable, keeps track of simulation time


<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

#10 is only used for simulation , they are ignored during synthesis

# 'reg' data type

Reg is a Verilog variable type and does not necessarily imply a physical register during synthesis
The reg variables are initialized to x at the start of the simulation
reg is an unsigned number, it cannot have negative value

    reg x,y;
    reg [16:0] bus;


## 32-bit counter with synchronous reset

    
     module simple_counter (clk, rst, count);
     input clk, rst; 
     output [31:0] count;
     reg [31:0] count; 
     always @(posedge clk)
     begin 
	 if (rst)
		 count = 32'b0; 
	 else 
		 count = count + 1; 
     end
     endmodule
    

![image](https://user-images.githubusercontent.com/73732585/235412956-0e80dde6-3367-4d4f-8502-41d54a06366c.png)

* count value increases at the positive edge of the clock.
* If “rst” is high, the counter is reset at the positive edge of the next clock.

## 32-bit counter with asynchronous reset

    
     module simple_counter (clk, rst, count);
     input clk, rst; 
     output [31:0] count;
     reg [31:0] count; 
     always @(posedge clk or posedge rst)
     begin 
	 if (rst)
		 count = 32'b0; 
	 else 
		 count = count + 1; 
     end
     endmodule
    

![image](https://user-images.githubusercontent.com/73732585/235413895-9f922c2a-e694-4ea5-aa00-e850e9a81bad.png)


* Here reset occurs whenever “rst” goes high.
* Does not synchronize with clock.	

## RTL Schematic

![image](https://user-images.githubusercontent.com/73732585/235414135-2eed2a72-ace7-434e-b1d7-bd4a6499a569.png)

# 'integer' data type

An integer is a general-purpose variable of 32-bits wide that can be used for other purposes while modeling hardware and stores integer values.

An "integer" variable is declared using the "integer" keyword, followed by the variable name

     integer count;     

This declares an "integer" variable named "count".

Integer values can be assigned to "integer" variables using the "=" assignment operator.


      count=10;     

This assigns the value 10 to the "count" variable.


# 'real' data type

* Used to store floating-point numbers. 
* When a real value is assigned to an integer, the real number is rounded off to the nearest integer.

         module real_example();

         // Declare some real variables
        real x;
        real y;
        real z;

        // Assign values to the variables
        initial begin
        x = 2.5;
        y = 1.2;
        end

       // Perform some calculations
       always @*
           z = x * y + 0.5;

      endmodule


      module real_example_tb();
 
        // Instantiate the module under test
        real_example dut();

        // Create signals for the testbench
        initial begin
          // Initialize input signals
           dut.x = 2.5;
           dut.y = 1.2;

            // Wait for some time to let the module settle
            #10;

          // Check the output signal
           $display("z = %f", dut.z);
       end

      endmodule




In this example, real_example_tb module that instantiates the real_example module and creates signals for the testbench. Initialize the x and y inputs to the real_example module and then wait for some time to let the module settle. Then display the output z using the $display function.

Output:

3.500000


This shows that the calculation (2.5 * 1.2 + 0.5 = 3.5) was performed correctly using the real data type.


# 'time' data type

 The time data type is used to represent a time value. It is a 64-bit data type that represents time in units of simulation time steps. 

 The system function “$time” gives the current simulation time.	


         module time_example();

             // Declare some time variables
             time t1;
             time t2;
             time delay;
  
             // Assign values to the variables
             initial begin
                 t1 = 100;
                 t2 = $time;
             end

            // Display the result
            initial begin
                 $display("t1 = %t", t1);
                 $display("t2 = %t", t2);
             end

        endmodule


**Output**

        t1 =    100
        t2 =    0



# vector

* A vector is a data type that represents a set of bits, where each bit can have a value of either 0 or 1

* Vectors are declared by specifying a range [range1:range2], where range1 is always the most significant bit and range2 is the least significant bit.	

      
         // Declare variables
        wire x,y;               // single bit variables
        wire [7:0] sum;         //MSB is sum[7], LSB is sum[0]
        reg [1:10] data;        //MSB is data[1], LSB is data[10]

       

![vector drawio](https://user-images.githubusercontent.com/73732585/235832431-53eef65e-25da-4c88-9439-3ac9afe00d01.png)

               module vector_example();

               // Declare a 4-bit vector signal
                     reg [3:0] my_vector;

                     initial begin
                         // Assign a binary value to the vector
                         my_vector = 4'b1010;

                         // Display the value of the vector
                         $display("my_vector = %b", my_vector);

                        // Access individual bits of the vector
                        $display("my_vector[2] = %b", my_vector[2]);

                       // Assign a new value to a subset of the vector
                       my_vector[1:0] = 2'b11;
                       my_vector[3:2] = 2'b01;
                       $display("my_vector = %b", my_vector);
                     end

                  endmodule


Output:

           my_vector = 1010
           my_vector[2] = 0
           my_vector = 0111


Part of a vector can be addressed and used in an expression.

              module vector_slice_example3();

    // Declare a 32-bit register
    reg [31:0] my_reg;
    reg start;
    reg stop;
    reg ack1;
    reg ack2;
    reg ack3;
    reg read_write; 
    reg [7:0] data1;
    reg [7:0] data2;
    reg [9:0] address;

    initial begin
        // Assign a binary value to the register
        my_reg = 32'b10101010101110101010111010101011;
        start = my_reg[31];
        address = my_reg[30:21];
        read_write = my_reg[20];
        ack1 = my_reg[19];
        data1 = my_reg[18:11];
        ack2 = my_reg[10];
        stop = my_reg[0];
        data2 = my_reg[9:2]; 
        ack3 = my_reg[1];
                     
        // Display the value of each slice
        $display("start = %b", start);
        $display("address = %b", address);
        $display("read_write = %b", read_write);
        $display("ack1 = %b", ack1);
        $display("data1 = %b", data1);
        $display("ack2 = %b", ack2);
        $display("data2 = %b", data2);
        $display("ack3 = %b", ack3);
        $display("stop = %b", stop);
    end
    endmodule



**Output:**

           start = 1
           address = 0101010101
           read_write = 1
           ack1 = 1
           data1 = 01010101
           ack2 = 1
           data2 = 10101010
           ack3 = 1
           stop = 1


# Multidimensional Arrays & Memories


Verilog supports multi-dimensional arrays and memories, which can be useful for modeling complex systems and data structures.

A multi-dimensional array is simply an array with more than one dimension.

The syntax for declaring a multi-dimensional array is as follows:

**data_type array_name [dim1][dim2]...[dimN];**


where data_type is the data type of the elements in the array, array_name is the name of the array, and dim1, dim2, ..., dimN are the dimensions of the array. Each dimension can be specified as a constant, a parameter, or a variable

> **Example:**

> **reg [31:0] reg_bank[15:0];   //16 32-bit register**

> **integer matrix[7:0][15:0];  // integer 32-bit default**

> **reg [7:0] my_array [0:3][0:3]; // A 4x4 array of bytes**


A memory in Verilog is a special type of multi-dimensional array that can be read and written using clocked or combinatorial logic. Memories are commonly used to model memory systems such as RAM, ROM, and cache. 

The syntax for declaring a memory in Verilog is as follows:

**reg [data_width-1:0] memory_name [0:address_width-1];**

> **Example:**

> **reg [7:0] my_memory [0:255]; // A 256-byte memory**

> **reg [15:0] my_memory [0:1023]; //1K 16-BIT WORDS**


    module multi_dim_array_and_memory_example;

        // Declare a 2x2 array of 8-bit values
        reg [7:0] my_array [0:1][0:1];
  
       // Declare a 256-byte memory
       reg [7:0] my_memory [0:255];
  
      // Write some values to the array and the memory
      initial begin
         my_array[0][0] = 8'hAA;
         my_array[0][1] = 8'hBB;
         my_array[1][0] = 8'hCC;
         my_array[1][1] = 8'hDD;
    
         my_memory[0] = 8'h11;
         my_memory[1] = 8'h22;
         my_memory[2] = 8'h33;
         my_memory[3] = 8'h44;
      end
  
      // Read and display some values from the array and the memory
     initial begin
          $display("my_array[0][0] = %h", my_array[0][0]);
          $display("my_array[1][1] = %h", my_array[1][1]);
    
          $display("my_memory[0] = %h", my_memory[0]);
          $display("my_memory[3] = %h", my_memory[3]);
     end

     endmodule

**Output:**

      my_array[0][0] = aa
      my_array[1][1] = dd
      my_memory[0] = 11
      my_memory[3] = 44

# Parameter

Parameters are constants typically used to specify the width of variables and time delays.

**Syntax:**

> **parameter identifier = constant_expression ;**

**Example:**

> **parameter HI = 25, LO = 5;**

> **parameter up = 2b’00, down = 2b’01, steady = 2b’10;**

> **parameter RED = 3b’100, YELLOW = 3b’010, GREEN = 3b’001;**