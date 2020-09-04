The computer core namespace is home to the three main classes that make the game run. 

1. The Computer base class - the base class of possible commands/hacks and data (Finished)
2. The Abstract Hacker Computer class - derived computer class used for the player computer. (In progress)
3. The Civilian Computer Class - derived computer class used for NPC computers. (In the future)

The way that these abstract classes are created and used is in the ComputerAndMonitorBridge Class, which serves as the controller in the MVC computer architecture format (Model = Selected Computer class, View = InteractWithMonitor Class). 

### Use:
This namespace should only be used if absolutely necessary to cut down on dependencies. If it is used, the library name is Hacker.Computer.Core. Currently, the hacker computer class **will not work** due to issues with Mirror, the Unity asset this game uses for multiplayer functionality!

Be **VERY cautious** when editing the base computer class, AbstractComputer (marked as Computer.cs). It is very delicate and also is the core of the entire project. Any changes should be recorded and stated _"why"_,  **otherwise will be reversed.**  