## File Structure

As the [System Specification](https://github.com/LBeghini/Algebra-of-Sets/wiki/System-Specifications) says, the program needs to read from a external file. When the program starts, it will search for a file called ```set.txt```, that have to be with the executable code, or in the folder before. The file structure should be one of these that follows:

```
project
│   executable.exe
│   set.txt    
│
```
or

```
project
│   set.txt
│
└───folder
    │   executable.exe
    │   
```

>If the program didn't find the set.exe file, it reports an error and closes.

## Formatting ```set.txt``` 

The file ```set.txt``` have to be written in a specific format so the program can function.  
Each line of this file should contain a definition of a `Set` or `Element`.
  
- For `Sets`, use:  
```
A = {1, 87, 4, -1, 43}
```  
*A single capitalized letter, followed by an equal sign, open brackets, n elements separated by a comma, close brackets.*  
  
- For `Elements`, use:
```
b = 30
```   
*A single non capitalized letter, an equal sign, a value*  

Spaces are disconsidered.  

>A validation for this file is not implemented, since the main subject of these work is to study Algebra of Sets. If the file is not written in the right way, the program may crash.  