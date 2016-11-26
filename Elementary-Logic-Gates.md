More detail coming soon...

## Logic Chips
* Nand (starting point for everything)
* Not
* And
* Or
* Xor
* Mux
* DMux
* Multi-bit / Multi-way versions of the above

## Resources

* http://logic.ly & http://sontrak.com/downloads.html
* Boolean circuits from truth tables: http://www.allaboutcircuits.com/textbook/digital/chpt-7/converting-truth-tables-boolean-expressions/
* Simplification of circuits using the properties of boolean algebra + Demorgan's Theorems: http://www.allaboutcircuits.com/textbook/digital/chpt-7/boolean-algebraic-properties/

## Observations 
* Starting with a truth table will get you to a functional logic circuit (once you have the basic AND/OR/NOT gates), but vastly simplified versions are often possible. Some tools can help, such as the above boolean simplification and the more complex Karnaugh Mapping (k-maps). [Add some examples]  
* Starting with a visual representation using something like Logicly is helpful. Makes it easier to create the hdl version.
* Mux/Demux can be hard to understand at first. Show how a mux is a bunch of input signals with a selector switch that chooses the right input based on a binary number. Also describe how a Mux is a fundamental decision-making device (it's used extensively in the ALU chip). Making decisions with logic chips is much different than in software. You compute the possible values first, and then use the Mux to choose which one to use. Similarly - a DMux takes one signal and decides which output to sent it to.

Next: [The Arithmetic Logic Unit](https://github.com/Matt-Hornsby/build-a-computer/wiki/The-Arithmetic-Logic-Unit-(ALU))