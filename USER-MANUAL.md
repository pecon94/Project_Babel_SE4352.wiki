# USER MANUAL FOR KWIC SYSTEM

## INTRODUCTION

The KeyWord In Context program will take a list of words using characters from A-Z and circularly shift each line so that every word combination possible by moving the first word to the end of the line is displayed. The next phase is reorganizing the list of combinations so they are in alphabetical order. 

##  RECOMMENDED INPUT

To get the best results would recommend following the list of acceptable inputs below. 
- alphabet characters (a-z, A-Z) 
- NO numbers 
- NO special characters

### Example Run
- The starting window for the KWIC program
![Starting TextBox](https://image.ibb.co/gq1nfT/implementation1.png)
- Input some lines for the text box and see the program divide the lines
![Example Lines and storage](https://image.ibb.co/cxzJn8/implementation2.png)
- Program shifts each line till it has shifted every word
![Circular Shifts](https://image.ibb.co/efO00T/implementation3.png)
- Program alphabetizes the list of shifted lines
![Alphabetized](https://image.ibb.co/k7xSfT/implementation4.png)
- Full view of the program in action
![Full View](https://image.ibb.co/gmLSEo/Screen_Shot_2018_06_25_at_3_15_59_PM.png)

# USER MANUAL FOR CYBERMINER SEARCH ENGINE

## INTRODUCTION

Cyberminer Search Engine program will allow a user to search or add to a stored list of url's and description words. The description words are circularly shifted like in the KWIC system of phase 1

![Full View](https://image.ibb.co/j1ed18/Screen_Shot_2018_07_26_at_11_05_42_AM.png)

The Cyberminer site has 2 sides to it, a database side and a search side. Allowing the user to search though the database manually or type out a key word or url to get a more limited list of related results.

![Search Side](https://image.ibb.co/iU0U8o/Screen_Shot_2018_07_26_at_11_06_02_AM.png)

User just needs to type a word or words into the search bar for the system to search through the database, finding results that match.

![Search Result](https://image.ibb.co/jmz0ET/Screen_Shot_2018_07_26_at_11_06_13_AM.png)

The search term is cleaned out to let the user enter a new search term easily and the results are listed below based on the last search. 

![Database Side](https://image.ibb.co/gL90ET/Screen_Shot_2018_07_26_at_11_06_34_AM.png)

Acts as the database for the search function to refer to, the user can add to the database but the site url currently requires http as the start of the address. The database stores key words for each url and circularly shifts the key words and alphabetizes them 