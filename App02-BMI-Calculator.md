#  Documentation

***

## Activity Diagram
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/activity%20diagram%20bmi.png)
## Class diagram
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/class%20diagram%20BMI.png)
# Testing

***

## Working

## Invalid Input Unit Selection


## Valid Black Box
### Metric
| Test No | Test | Data Entered | Expected Result | Actual Result | Comments |
| ---- | ---- | ---- | ---- | ---- | ---- |
1 | Underweight min | Height = 160 Weight = 45 | 17.58 | 17.578124999999996 | correct
2 | Underweight max | Height = 160 Weight = 47.3 | 18.48 | 18.476562499999996 | correct
3 | Normal min | Height = 1.60 Weight = 47.4 | 18.52 | 18.515624999999996 | correct
4 | Normal  max | Height = 1.60 Weight = 63.6 | 24.84 | 24.843749999999996 | correct
5 | overweight min | Height = 1.60 Weight = 63.7 | 6.56168 | 6.56169609902196 | 0.000016 out
6 | overweight max | Height = 1.60 Weight = 76.5 | 2 | 2.0000062137273664 | correct when rounded
7 | obese I min | Height = 1.60 Weight = 76.6 | 6.56168 | 6.56169609902196 | 0.000016 out
8 | obese I max | Height = 1.60 Weight = 89.3 | 2 | 2.0000062137273664 | correct when rounded
9 | obese II min | Height = 1.60 Weight = 89.4 | 6.56168 | 6.56169609902196 | 0.000016 out
10 | obese II max | Height = 1.60 Weight = 102 | 2 | 2.0000062137273664 | correct when rounded
11 | obese III min | Height = 1.60 Weight = 103| 6.56168 | 6.56169609902196 | 0.000016 out

### Imperial
| Test No | Test | Data Entered | Expected Result | Actual Result | Comments |
| ---- | ---- | ---- | ---- | ---- | ---- |
1 | Underweight min | Feet = 10560 | 2 | 2 | correct
2 | Underweight max | Feet = 6.56168 | 2 | 1.9999950930303028 | correct when rounded
3 | Normal min | Miles = 2 | 10560 | 10560 | correct
4 | Normal  max | Miles = 2 | 3218.69 | 3218.68 | 0.01 out
5 | overweight min | Metres = 2 | 6.56168 | 6.56169609902196 | 0.000016 out
6 | overweight max | Metres = 3218.69 | 2 | 2.0000062137273664 | correct when rounded
7 | obese I min | Metres = 2 | 6.56168 | 6.56169609902196 | 0.000016 out
8 | obese I max | Metres = 3218.69 | 2 | 2.0000062137273664 | correct when rounded
9 | obese II min | Metres = 2 | 6.56168 | 6.56169609902196 | 0.000016 out
10 | obese II max | Metres = 3218.69 | 2 | 2.0000062137273664 | correct when rounded
11 | obese III min | Metres = 2 | 6.56168 | 6.56169609902196 | 0.000016 out
12 | obese III max | Metres = 3218.69 | 2 | 2.0000062137273664 | correct when rounded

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