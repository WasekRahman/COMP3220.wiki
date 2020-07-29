Welcome to the COMP3220 wiki! (UML diagrams are not implemented yet) 

For phase 3 the goal is to find existing design patterns within the code we used for phase 2 and we need 5 minimum design patterns within it. Once each design pattern is found we have to design the UML illustration (this is mostly done with sequence diagrams) 

A. pattern design 1: Scanner sc object in CRUD acts as controller for entire program, this object controls which CRUD operation the program proceeds to move forward with. sc acts as the root object for the program.

pattern design 2:It also acts as the information expert as to which file manipulation the user calls, and hence Scanner sc in CRUD has another design pattern use

B. pattern design 3: The File object called file in the Create class which is created for the file sent to the the class from the CRUD class. file is a creator for outputfile which is of type Filewriter and writer which is of type CSVWriter. File aggregates outputfile and writer.

C.pattern design 4: In the Update class, object reader of type CSVReader supports low coupling since it is only dependant on another object of type FileReader which passes the fileName as a parameter 
 
pattern design 5: object reader also maintains high cohesion as it has a crucial responsibility of allowing the program to read the file that file manipulation is desired over 
