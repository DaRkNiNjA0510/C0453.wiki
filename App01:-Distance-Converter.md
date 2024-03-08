# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screenshot 1](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/7f11b625-9d45-426e-aedc-13545e23bb57)


### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![screen shot 2](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/a623c132-3371-4b8e-b321-eb707ad5a405)

### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![screenshot 3](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/6daefa96-b01f-404a-903d-086b3c8cef20)

### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

# Testing of Distance Calculator 

![Distance Calculator 4](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/6ed24eb2-be17-408f-b44b-d4cb316517e0)


### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | ok | Working as intended |
| 02 | Feet to Miles | feet = 10560 | 2.0 | ok | Working as intended |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | ok| Working as intended |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | ok | had to add a equation into the coding for it to process the result |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | ok  | had to add a equation into the coding for it to process the result |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | ok | had to add a equation into the coding for it to process the result |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error | preforms the error but then crashes |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Error | preforms the error but then crashes |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error | preforms the error but then crashes |

## Evaluation

1. One limitation I found was that all the calculations was outputting just 0 so I had to add more equations into the coding so it out putted the right answer.

2. Another limitation with this is there's no display of the error message when inputting data incorrectly, the program just crashes and an error is displayed with the coding.

3. Another Limitation that I found is that sometimes making little changes with in the coding sometimes causes a lot more errors then I anticipated so I decided to keep with the coding with provided in the lesson videos provided.

4. One Extension I could think off is possibly think off is something that would help people who are a novice to C# Coding in general (Myself being one).
 
5. Another Extension I could think off is that if there any error that has occurred when coding you have like an option to put the coding into like a error checking extension to see how to overcome the error and making life easier then having to search the internet to find a workaround
