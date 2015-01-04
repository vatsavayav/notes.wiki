## Data types:  
### Basic types:   
int - 4  
char - 1  
float - 4 single precision  
double - 8 double precision  
  
### 2's complement:   
negate decimal value of last bit and add it with decimal value of rest of bits.  
ex:   
111  =   - (1 * 4) + (2 + 1) =  - 1  
011  =   - (0 * 4) + (2 + 1) =  3  
So a 2's complement of n bits can be represented by -1*2power of n to 2power of n-1  
  
### 1's complement:   
negate (decimal value - 1) of last bit and addi it with decimal value of rest of bits  
ex:  
111  =   - (1 * (4 - 1)) + (2 + 1) = 0  
011  =   - (0 * (4 - 1)) + (2 + 1) = 3  

  
## Qualifier  
const - compiler give warning and may choose to ignore the const qualifier when value is modified.  


## Modifiers  
### short  
sizeof(short) <= sizeof(int) <= sizeof(long)  
Typically: short - 2bytes, int - 4bytes, long - 4 or 8bytes  
unsigned without trailing int is same as unsigned int  
all types except char default as signed  

###Static:   
keyword used: static  
storage: memory  
default value: zero  
scope: local to the block in which its declared  
lifetime: value persists between function calls.  
Keyword optionality: mandatory to use the keyword  
   
### Extern:  
Extern is used when a file needs to access a variable in another file that it may not have #included directly.  
Keyword used: extern  
storage: memory  
default value: zero  
scope: Global (all over the program)  
Lifetime: persists till program ends  
Keyword optionality: optional if declared outside all functions.  
Notes:  
1. Declaration can be done any number of times but definition only once.  
2. “extern” keyword is used to extend the visibility of variables/functions().  
3. Since functions are visible through out the program by default. The use of extern is not needed in function   declaration/definition. Its use is redundant.  
4. When extern is used with a variable, it’s only declared not defined.  
5. As an exception, when an extern variable is declared with initialization, it is taken as definition of the variable as well.  
Ex:extern int a = 0;  
  
### Volatile:  
Indicates to compiler that value of variable may be changed by external entities other than program itself  
External entities could be hardware registers  
Operations on volatile variables are not atomic  
  
### auto:  
automatically created and destroyed when in and out of scope.  
Keyword used: auto  
storage: memory  
default value: Garbage value (random value)  
Scope: Local to which is defined  
lifetime: within the block  
keyword optionality: optional  
  
###register:  
hint to compiler to attempt to optimize the storage of the variable by storing it in a register of CPU when program is run.  
Most compilers do this and compilers can ignore this (VC++).  
Keyword used: register  
Storage: register  
default value: garbage value  
Scope: local to the block its defined  
Lifetime: persists till control remains within the block  
Keyword optionality: Mandatory to use the keyword.  

## Tidbits:  
  
## Basics:  
1. sscanf(&s, "%s", word); - %s is non-white space characters, which is gets first word in the buffer.  
2. In C/C++, 'main' should always return int  
int main() or int main(int argc, char *argv[]) are the two acceptable definitions of main.  
3. int fun() - accepts any number of arguments. by being specific 'int func(void)', func can only be called with no arguments.  
4. int x = 032;  
  printf("%d", x);  
0(zero) at beginning indicates its an octal number giving output 24(3*8+2)  
5. steps to read complicated declarations.  
a Convert C declaration to postfix format and read from left to right.  
b To convert expression to postfix, start from innermost parentheses, If innermost parentheses is not present then start from declarations name and go right first. When first ending parenthesis encounters then go left. Once whole parenthesis is parsed then come out from parenthesis.  
c Continue until complete declaration has been parsed.  
  
## Variable Scope:  
1. How Linkers Resolve Global Symbols Defined at Multiple Places?  
Strong symbol - A global variable declared and assigned a value  
Weak symbol - A global variable declared but not assigned a value.  
Given this notion of strong and weak symbols, Unix linkers use the following rules for dealing with multiply defined   symbols:  
  
Rule 1: Multiple strong symbols are not allowed.  
Rule 2: Given a strong symbol and multiple weak symbols, choose the strong symbol.  
Rule 3: Given multiple weak symbols, choose any of the weak symbols.  