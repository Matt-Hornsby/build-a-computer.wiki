More details coming soon...

## New logic chips: Adders
* Half Adder (2-bit addition)
* Full Adder (3-bit addition)
* Adder (n-bit addition. We need a 16-bit adder)
* Incrementer 

## Observations
* ALU design is very clever. By creating simple logic circuits that can negate and/or zero out x and y inputs based upon binary input patterns, plus a simple AND gate, we can do many math basic operations. Walk through some examples.
* Importance/relevance of Two's Complement (Radix complement)
* Multibit AND - if you AND anything with -1(in twos complement form), you get the original number  
      0111001000  <---- 456 in decimal  
    & 1111111111  <---- -1 in decimal (twos complement)  
    ------------  
      0111001000  <---- 456   

Next: [Sequential Logic & Memory Circuits](https://github.com/Matt-Hornsby/build-a-computer/wiki/Sequential-Logic-&-Memory-Circuits)