#  Documentation

***

## Activity Diagram
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/activity%20diagram%20bmi.png)
## Class diagram
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/class%20diagram%20BMI.png)
# Testing

***

## Working
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/Working.png)
## Invalid Input Unit Selection
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/wrong%20input%20unit.png)
## Invalid Output Unit Selection
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/Wrong%20output%20unit.png)
## Valid Black Box

| Test No | Test | Data Entered | Expected Result | Actual Result | Comments |
| ---- | ---- | ---- | ---- | ---- | ---- |
1 | Feet to Miles | Feet = 10560 | 2 | 2 | correct
2 | Feet to Metres | Feet = 6.56168 | 2 | 1.9999950930303028 | correct when rounded
3 | Miles to Feet | Miles = 2 | 10560 | 10560 | correct
4 | Miles to Metres | Miles = 2 | 3218.69 | 3218.68 | 0.01 out
5 | Metres to Feet | Metres = 2 | 6.56168 | 6.56169609902196 | 0.000016 out
6 | Metres to Miles | Metres = 3218.69 | 2 | 2.0000062137273664 | correct when rounded

## Invalid Black Box
| Test No | Test | Data Entered | Expected Result | Actual Result | Comments |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 1 | invalid input unit selected | 5 | error Message & repeat | error Message & repeat | correct
| 2 | invalid input unit selected | y | error Message & repeat | terminal closes | incorrect
| 3 | invalid output unit selected  | 3 | error Message & repeat | error Message & repeat | correct
| 4 | invalid output unit selected  | h | error Message & repeat | terminal closes| incorrect
| 5 | invalid distance | Miles = 1.0m | error Message & repeat | terminal closes | incorrect

# Evaluation

***

* limitation: the input error message only come up if the wrong input is a number. any other character causes the program to stop
* improvement: add rounding to the output, it will make the output more readable 
* 
*
* 