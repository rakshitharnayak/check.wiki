
!
**Fetch:** Retrieve the instruction from memory using the program counter (PC) as the address.

**Decode**: Interpret the instruction to determine the operation to be performed (e.g., add, subtract, AND, OR, slt) and the operands involved.

**Read:** Access the register file to retrieve the values of the registers specified by the instruction's fields.

**Execute:** Perform the operation specified by the instruction using the operands obtained from the register file. This is typically done by passing the operands to the ALU (Arithmetic Logic Unit).

**Write:** Store the result of the operation back into the register file, if applicable.

**Update:** Increment the program counter (PC) to prepare for fetching the next instruction.

Ex: **`add $t0,$s1,$s2`**

To understand the instructions, please check this [page](https://github.com/muneeb-mbytes/computerArchitectureCourse/wiki/MIPS-Instruction#3-r-format)

Let's get a better understanding of how it works!!

# Fetching instruction

![fetching drawio](https://github.com/rakshitharnayak/check/assets/73732585/bc8b667f-8697-4e43-a26c-486bf41cbd89)

**Program Counter (PC):** This is a special register that keeps track of the memory address of the next instruction to be fetched and executed. After each instruction is fetched, the PC is typically incremented to point to the next sequential instruction.

**Instruction Memory:** This is where the program's instructions are stored. It's assumed to have fixed contents, meaning the instructions cannot be modified during normal operation. This type of memory is often referred to as read-only memory (ROM). The instruction memory is accessed by providing it with an address (typically from the PC), and it outputs the instruction stored at that address.

The instruction memory behaves like a combinational circuit, meaning it produces an output based solely on its inputs (the address) without the need for a clock signal. This is because the fetching of instructions doesn't involve any internal state changes or sequential logic; it's a direct mapping from addresses to instructions.