Assignment # 5 & 6
Review (part 1 of 2) for test # 2
Statement
	Due date is March 26th via Blackboard. Hand in the header files only. This assignment, which happens to be the first review for test 2 as well, focuses on using passing by reference. On the next review we’ll work on how to apply this functions.
Instructions
	Function 1 – name it “pie”, no arguments, and returns a double with the value: 3.14159265;
	Function 2 – name it “Exponent”. It receives a double on its argument and returns a double. This function calculates the power of the input double, using as the base the Euler constant e: 2.718281828.
	Include the following variables to the PLC structure declaration: a double named System_T, System_D, System_G, and an array of 2 elements, type double, named CharacteristicEffects. Remove the Alarm_1 and Alarm_2 members.
	Function 3 – name it “Equation_1”. This function receives the memory address of a variable type PLC (structure). This is a void function.
	This function has a failsafe. If the member System_T of the input structure is equal to 0, the value assigned to the first element (index 0) of CharacteristicEffects should be 0.
	If it is not 0, the same element in the array receives the value of the following equation (remember: this are members of the input structure. A label must be defined to identify such input):
.CharacteristicEffects [0] = 〖-e〗^((1/(.System_T)) )
	Hint: Question 2 of this assignment is useful here. Notice the negative sign in front of the exponent. 1/System_T is the power of the exponent.
	Function 4 – name it “capacitance”. This function receives two doubles on its argument, and returns a double. Doubles are used here to be able to handle large decimal values.
	The first input of this function will represent a frequency; the second value, a capacitor. Mind the order requested.
	This function calculates the capacitance (i.e. capacitive reactance) according to the input values and returns the result characterized by the following equation:
XC = 1/(2  π f C)
Where: XC is the value returned by the function, π is a constant (hint: problem 1 of this assignment is useful here), f is the input frequency (in Hertz), and C is the value of the capacitor (in Farads). Remember: In C/C++, there is no implied math; you have to be specific when multiplying, dividing, and using brackets.
	Function 5 – Name it “inductance”. Just as problem 5, this function receives two doubles on its argument, and returns a double with the result of the following equation:
XL=2 π f L
Where: XL is the value returned by the function, π is a constant (hint: problem 1 of this assignment is useful here), f is the input frequency (in Hertz), and L is the value of the input inductor (in Henry). Remember: In C/C++, there is no implied math; you have to be specific when multiplying, dividing, and using brackets.
	From the structure “Filter_RC”, include the following members: “cap_LP” and “cap_HP”. Both doubles. Remove both Capacitance_LP and Capacitance_HP, leaving only a single double member called Capacitance. This has to be done in your header file.
	In the same structure, please include the following double variables: Fl (F lower case L), Fr (F lowercase R), and Fh (F lowercase H).
	Function 6 – Name it “Equation_2”. This function will return a value with decimals that will be stored in the second element of the array CharacteristicEffects (index 1), of the structure PLC. That means, this function is a void, and receives in its argument the memory address of the structure PLC.
.CharacteristicEffects [1] = .System_G * (1 + .CharacteristicEffects [0]);
Remember these are members of the input structure. They are missing the name you assign to such input.
	Function 7 – Name it “Equation_3”. This function is a void, and receives the memory address of a structure Filter_RC. This function performs the following calculation:
Fh = 1/(〖2 π  Resistance〗_HP  〖 cap〗_HP )
Remember Fh, the resistance, and cap are members of the input structure.
 
	Function 8 – Name it “Equation_4”. This function is a void, and receives the memory address of a structure Filter_RC. This function performs the following calculation:
Fl = 1/(〖2 π  Resistance〗_LP  〖 cap〗_LP )
Remember Fh, the resistance, and cap are members of the input structure.
	Function 9 – Name it “Equation_5”. This is a void function that receives the memory address of a structure Filter_RC. This function first calls for the functions Equation_3 and Equation_4, and then performs the following calculation.
Fr = √(Fh*Fl)
Remember Fh, the resistance, and cap are members of the input structure.
	Function 10 – Name it “impedance”. This function will return a double, and will receive three doubles on its argument. It will return the result of the following equation:
Z = √(〖first input〗^2+ (second input-third input)^2 )
Where Z is the result to be returned by the function
	Include two more members to the structure Filter_RC: Frequency, Impedance and Amplitude. Delete the member Period.
Testing
Almost all these functions are self-sufficient. In the next review (not part of the assignment) we’ll test them so see what they could be used for.
