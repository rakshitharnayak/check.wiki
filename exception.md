# What are Exceptions?
An exception is an unexpected event from within the processor. EXCEPTION refers to **unusual events** or happenings that deviate from the expected flow of execution. These exceptions can originate from internal sources within the processor or from external factors. They can also be classified based on whether they occur synchronously or asynchronously.

![image](https://github.com/rakshitharnayak/check/assets/73732585/62faad38-61af-4432-8171-e459507ec28d)

### Synchronous Exceptions: 
These exceptions are **_synchronized with the clocks and instructions of the processor_**. This means that one can predict when they might occur, although their actual occurrence is not guaranteed. Synchronous exceptions occur within specific time slots or clock periods, making it possible to anticipate them to some extent. Examples of synchronous exceptions include division by zero or invalid memory accesses.

![image](https://github.com/rakshitharnayak/check/assets/73732585/94c58f97-b9ba-483f-b6cc-335f840bb398)

### Asynchronous Exceptions: 
In contrast, asynchronous exceptions **_can occur at any time and are not synchronized with the processor's clocks or instructions_**. Unlike synchronous exceptions, the timing of asynchronous exceptions cannot be precisely determined. These exceptions are often triggered by external events or conditions beyond the control of the program or processor. Examples of asynchronous exceptions include hardware interrupts or system crashes like keyboard interrupts, hardware malfunctions and disk failure

### Intentional Exceptions: 
These are deliberately triggered by the program or the system to handle specific conditions or events. For example, a program might intentionally raise an exception to handle an error condition or to signal a specific event.

**Example:**

For instance, consider a program that calculates the average of a list of numbers entered by the user. The program expects the user to input numerical values, but if the user enters a non-numeric value, it will raise an intentional exception to handle this error.

### Unintentional Exceptions: 
These occur due to unexpected events or errors that are beyond the control of the program or the system. They can be caused by hardware failures, external interference, or unexpected inputs.

**Example:**

An example of an unintentional exception could be a program encountering a divide-by-zero error due to a logical flaw or a bug in the code.

**Handling Exceptions:**

Handling exceptions in programming means dealing with unexpected problems that might happen while the program is running. This includes recognizing when something goes wrong, figuring out what went wrong, and then deciding what to do about it. It's like having a backup plan for when things don't go as expected, so the program can recover gracefully and keep running smoothly



