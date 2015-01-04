SED
1. s substitute
echo day|sed s/day/night/
out: night
2. & - To refer to matched string
example.
echo day | sed 's/day/(&)/'
out: (day)
3. As described in regular expressions \(\) and \1-\9 could be used for back tracking
4. /g - for global replacement
5. /1, /2 - to specify which occurrence.
sed 's/[^ ]*//2' <old >new
This is to be not confused by \2 which is referred in back tacking in point 3 above.
this can also be used for single character.
sed 's/./&:/80' <old >new - puts a : after 80th character.
6. /p - will print modified output when sed is used with -n option.
7. /w <filename> - will write output to file 
8. /r <filename> - read file 
9. /I - ignore case

Command line options
1. -e - use this to run multiple substitutions.
sed -e 's/the/an/g' -e 's/a/the/g' <test >test
2. Filenames at the command line
sed 's/^#.*//'  f1 f2 f3
3. -n - no printing unless explicit /p is provided.
4. sed '/PATTERN/p' file would print matched lines twice.
sed -n '/PATTERN/p' this is similar to grep
5. -f <scriptfile>

Addresses and ranges of text
sed can be proceeded by an address, range or restriction like the below examples
Specifying a line by its number.
Specifying a range of lines by number.
All lines containing a pattern.
All lines from the beginning of a file to a regular expression
All lines from a regular expression to the end of the file.
All lines between two regular expressions.
ex 1: sed '3 s/[0-9][0-9]*//' <file >new - deletes first number on line 3
ex:2: sed '/^#/ s/[0-9][0-9]*//' - This deletes first number on all lines that starts with #
ex3: same as above with custom character for matching.
sed '\_^#_ s_[0-9][0-9]*__'
ex4: sed '1,100 s/[0-9][0-9]*//' this deletes first number on all lines from 1-100
ex5: sed '5,$ s/[0-9][0-9]*//' this deletes first number on all lines from 5-till end of file
ex6: sed '/start/,/stop/ s/#.*//' - This will delete comments between the lines that match the expression 
or sed '1,/start/ s/#.*/ /stop/,$ s/#.*/ ' - This will delete comments from all lines except bettern start and stop.

d - delete matched lines with d
sed '1,100 d' - deletes first 100 lines
p - for print
! - to reverse restriction
sed -n '/PATTERN/ !p' - this will print all lines that do not have pattern.
q - to qui
sed '11 q' - once 11 lines are reached script quites
{} - to group commands.
sed -n '
	/begin/,/end/ {
	     s/#.*//
	     s/[ ^I]*$//
	     /^$/ d
	     p
	}
'
r - to read file
sed '/INCLUDE/ r file' <in >out
this will read file after line which has INCLUDE

Adding, changing and inserting lines
a - to add
sed '/WORD/ a\
Add this line after every line with WORD
'
i - to insert line before
sed '/WORD/ i\
Add this line after every line with WORD
'
c - to change current line with a new line
sed '/WORD/ c\
Add this line after every line with WORD
'
