# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
![BMI Activity Diagram](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/1fa2cae9-6281-4508-9bd3-1fa8fbcf3c78)

### UML Class Diagram

## Testing
### Console Screen Shots
![UML Class Diagram](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/6386aad8-8fb7-4290-a42a-ee1484543ce2)

1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

# Starting Application
![BMI Calculator 1](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/c85acb00-9104-4b4c-8349-a09ae570b965)

# Inputting Values
![BMI Calculaor 3](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/3b954e2a-8093-4bd2-9d13-bbac74d94d64)

# Outputting Results
![BMI Calculator 2](https://github.com/DaRkNiNjA0510/C0453/assets/113191079/b81197fd-a24c-41e3-8bc2-7b09bbce20e0)



### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | 17 |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | 18 |  |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*

1. Without further guidance of how to add the BAME Coding into the code I would of been unable to add it in
 
2. After finishing coding from the included video I started having conflictions with different codes and it took me a while to correct the conflictions and everything is working as intended

3. Sometimes when I was running some tests within the program.cs file I ran into some errors where the code didn't function as intended so I had to add a layer of code to bypass the selection section of coding and it went straight into the BMI coding
 
4. although i followed the video tutorial i could not get the Web side of the testing working as intended so i reverted back to the console based application testing for obtaining testing screenshots
 
5. the built in helper that came with the assignment did help me understand what section of code was needed in certain areas and help clear up some errors i missed or accidentally made