#  Documentation

***

## Activity Diagram
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/activity%20diagram%20bmi.png)
## Class diagram
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/class%20diagram%20BMI.png)
# Testing

***

## Working
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/bmi%20working.png)
## Invalid Input Unit Selection
![](https://github.com/triciaglassborow/CO453/blob/master/ConsoleAppProject/Screenshots/Invalid%20input%20bmi.png)

## Valid Black Box
### Metric
| Test No | Test | Data Entered | Expected Result | Actual Result | Comments |
| ---- | ---- | ---- | ---- | ---- | ---- |
1 | Underweight min | Height = 1.60 Weight = 45 | 17.58 | 17.578124999999996 | correct
2 | Underweight max | Height = 1.60 Weight = 47.3 | 18.48 | 18.476562499999996 | correct
3 | Normal min | Height = 1.60 Weight = 47.4 | 18.52 | 18.515624999999996 | correct
4 | Normal  max | Height = 1.60 Weight = 63.6 | 24.84 | 24.843749999999996 | correct
5 | overweight min | Height = 1.60 Weight = 63.8 | 24.92 | 24.921874999999993| correct
6 | overweight max | Height = 1.60 Weight = 76.5 | 29.88 | 29.882812499999993 | correct
7 | obese I min | Height = 1.60 Weight = 76.6 | 29.92 | 29.921874999999993 | correct
8 | obese I max | Height = 1.60 Weight = 89.3 | 34.88 | 34.88281249999999 | correct
9 | obese II min | Height = 1.60 Weight = 89.4 | 34.92 | 34.92187499999999 | correct
10 | obese II max | Height = 1.60 Weight = 102 | 39.84 | 39.84374999999999 | correct
11 | obese III min | Height = 1.60 Weight = 102 | 40.23 | 40.23437499999999 | correct

### Imperial
| Test No | Test | Data Entered | Expected Result | Actual Result | Comments |
| ---- | ---- | ---- | ---- | ---- | ---- |
1 | Underweight min | Height = 63 Weight = 100 | 17.7 | 17.712270093222475 | correct
2 | Underweight max | Height = 63 Weight = 104 | 18.4 | 18.42076089695137 | correct
3 | Normal min | Height = 63 Weight = 105 | 18.6 | 18.597883597883598 | correct
4 | Normal  max | Height = 63 Weight = 140 | 24.8 | 24.797178130511465 | correct
5 | overweight min | Height = 63 Weight = 141 | 25.0 | 6.56169609902196 | correct
6 | overweight max | Height = 63 Weight = 168 | 29.8 | 29.756613756613756 | correct
7 | obese I min | Height = 63 Weight = 169 | 29.9 | 29.933736457545983| correct
8 | obese I max | Height = 63 Weight = 170 | 30.1 | 30.110859158478206 | correct
9 | obese II min | Height = 63 Weight = 198 | 35.1 | 35.0702947845805 | correct
10 | obese II max | Height = 63 Weight = 224 | 39.7 | 39.67548500881834 | correct
11 | obese III min | Height = 63 Weight = 452 | 40.0 | 40.029730410682795 | correct

# Evaluation

***

* limitation: there is no error check, if you entre the wrong input the terminal closes
* improvement: add rounding to the output, it will make the output more readable 