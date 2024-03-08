# How will a processor design be implemented?
To achieve use the register or counter which is called as _**program counter(PC)**_ to supply the address of an instruction to be executed.

**Step 1:**
 **Fetch the instruction**

The processor fetches the instruction from memory based on the address stored in the program counter (PC). The PC points to the memory location where the next instruction is stored. This fetched instruction is then stored in a special register within the processor

**Step 2:**
 **Decode the Instruction**

Once the instruction is fetched, the processor decodes it to determine the operation to be performed and the operands involved. For example, if the instruction is an ADD operation, the processor identifies that it needs to add two operands


**Step 3:**
**Read Operands**

Based on the instruction, the processor reads the required operands. These operands could be stored in registers, memory locations, or immediate values within the instruction itself. For instance, in the case of an ADD operation, the processor would read the values from the specified registers or memory locations

**Step 4:**
**Execute the Operation**

After fetching the instruction, decoding it, and reading the operands, the processor executes the operation specified by the instruction. For example, in the case of an ADD operation, the processor adds the values of the operands together


![image](https://github.com/rakshitharnayak/check/assets/73732585/9d82d895-7b66-4213-8769-4e7838afe448)
