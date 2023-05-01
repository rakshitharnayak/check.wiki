Register data type

* A **register** is a data object that stores its value from one procedural assignment to the next. They are used only in functions and procedural blocks.

* A **register** is a variable that can hold any value

* Unlike a net that is continuously driven and cannot hold any value

* Reg is a Verilog variable type and does not necessarily imply a physical register during synthesis


![registerdatatype drawio](https://user-images.githubusercontent.com/73732585/235410348-db461405-bde5-45bc-94d8-66abd10bea16.png)


<html>
<body>
<!--StartFragment-->

type | explanation
-- | --
reg | unsigned variable of any bit size
integer | signed 32-bit variable, used for loop counting
time | unsigned 64-bit variable, keeps track of simulation time
real | double-precision floating point variable

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>