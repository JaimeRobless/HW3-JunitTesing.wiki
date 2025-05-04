## A.Functional Description 
This java code is a method that takes an integer k and integer array called “list”. It then initializes an integer variable called “average” with zero. There is then an integer variable “n” that is chosen by selecting the smaller number between “k” and “list.length” using the “Math.min” function. There is then an if statement that checks if the “n” is bigger than than zero and then continues with a “for” loop. The for loop will then iterate through the “n” number of elements in the list and adding it to the variable “average” and then dividing it by  “n”  to get the average and storing it into the variable “average”. Finally, “average” is returned.

## B.Functional Test Cases
1-The variable “n” will be given the number 3 and “list[]” will be given {1,2,3,4,5}. Should return 2
2-The variable "n" will be given the number 5 and "list[]' will be given {1,2,3,4,5}/ Should return 3

## C.Partition Test Cases
1-"k" is less than list.length
2-"k" is greater than or equal to list.length
3-"k" is 0
4-list is empty

## D.Boundary Test Cases
1- "k" = 1
2- "k" = list.length
3- "k" = list.length + 1
4- empty list with k =0

## E.Junit Testing
![Junit Testing](https://github.com/user-attachments/assets/2ef4792c-2a2c-4204-8207-407524507700)

## F.Compile and Run Test Cases
Since there were no errors I added one myself which was changing " i < n" to "i <= n" and then ran the test

![Captura desde 2025-05-04 17-51-35](https://github.com/user-attachments/assets/c2e71020-e319-403b-a058-820114c4d7db)

As we can see there are error thrown because the fault causes the loop to run one extra iteration 

## G.Measure Code Coverage
As seen in part E we get 100% code coverage when using the original code
