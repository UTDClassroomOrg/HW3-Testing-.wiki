
<img width="603" alt="Screenshot 2025-05-04 at 9 09 54 PM" src="https://github.com/user-attachments/assets/7b5ced51-f3ca-47f6-8edf-dd925a153d20" />

### a. (10 pts) Write a brief functional description for the function
The following code will be of a class named Average that contains a method named average. This function will take two parameters, an integer named k, which is the number of elements to average, and an integer array list. This method will initialize the average to 0, and calculate n, which is the minimum between k and the length of the array list. Using the minimum value will ensures that the program does not attempt to read out of bounds elements in the array. Then the program checks if the value of n is > 0, if its not, it will return the average of 0. Otherwise, it loops through the n elements of the array and sums them up. After the loop it calculates the average by dividing by the amount of n elements and returning the average up to n.

### b. (10 pts) Generate functional test case based on functional description.
Case 1: Empty List
Let k = 1, List = {}
The program will initialize average to 0. Then it will calculate the minimum between k and the list length and store it to n. Since the list has a length of 0, n = 0. The we check if n > 0, since n is not > 0, we return the average of 0. Expected Outcome : 0.

Case 2: K is less than List Length
Let K = 2, List = {1,2,3}
The program initializes the average to 0. It calculates the min between k and the length of the list. In this case, n = k = 2. We check the if conditional, since n > 0, we iterate the loop n times or 2 array iterations. We sum the first two elements and divide by n: 3 / 2 = 1 due to integer division. Expected Outcome : 1.

Case 3: K is greater than list length
Let K = 3, List = {1}
The program sets average to 0. It calculates and stores the minimum between k and the list length to integer n, in this case the minimum is the length of the list. n = 1. Since n > 1, it will iterate the loop n times, and sum the elements. The it will divide by n. 1 / 1 = 1. Expected Outcome: 1

Case 4: K = 0
Let k = 0, List = {1,2,3,4}
The programs sets average to 0. It stores the minimum between k and the length of the list to int n. Since k is the minimum, n = 0. Since n is not greater than 0, it will return the average of 0.
Expected Outcome : 0.

Case 5: K = List Length
Let k = 3, List = {2,4,6}
The programs initializes average = 0. Then calculates the min between k and the length of the list, since both are equal, n = k = list.length => n = 3. Since n > 0, we iterate the first three elements, sum them, and then divide the total sum from the loop to return the average. (2 + 4 + 6) = 12 => 12 / 3 = 4. Expected Outcome : 4 

### c. (10 pts) Identify and specify the partitions and generate partition test cases.
The partitions for the program will be generated from the line : int n = Math.min(k, list.length);. This statement will determine how many elements from the given array list will be considered in the average calculation. <br>

**Partitions for integer k:** <br>
Case 1: k < 0, invalid since it will be out-of-bounds read, if k < list.length. This results an average of 0.

Case 2: k = 0. 
The program will first initialize the average to 0. Since k <= list.length, the minimum will always be 0, given invalid negative input. Therefore the program skips the loop and returns an average of 0.

Case 3: 0 < k <= list.length
When given a k value greater than 0 and less than or equal to the length of the list, the program will sum the values of the array list up to integer k. Then it will divide by k elements to return the average up to k. <br>

Case 4: k > list.length
Since k will be always greater than the length of the list, the minimum value will be the length of the array list. Therefore, to calculate the average, we sum all the elements in the array, and divide by the amount of elements to return the average.

**Partitions for the list length:**

Case 1: List Length = 0
Here, given that k is not negative, the minimum n value will always be the list length of 0. The program sets the average to 0, skips the loop, and returns the average of 0.

Case 2: List Length > 0
Here the program may be able to process all elements of the array to the average depending on the value of k. If k > list.length, then the average will be of all the elements, otherwise if k < list.length, then we find the average up to k.

### d. (10 pts) Generate boundary value test cases.

### Boundary Value Analysis

Possible size of the array list
| Category | Test Inputs        | Description         |
|----------|--------------------|---------------------|
| Invalid (min - 1)  | -1                | Below minimum  (Size cannot be less than 0)     |
| Valid (min >=0)   | 0, 1, 2, 3         | Acceptable values (Size of list is >= 0)   |

Possible Values for k (assuming list length = 5)

| Category             | Test Inputs     | Description                                             |
|----------------------|------------------|---------------------------------------------------------|
| Invalid (min - 1)    | -1               | Below minimum (negative index, treated as 0 elements)   |
| Valid (min to max)   | 0, 1, 2, 3        | Acceptable values (uses k elements <= list length)     |
| Invalid (max + 1)    | 6                | Above maximum, program will use the size of the array as the minimum n value for loop iteration |

### e.(10 pts) Implement the average function in a class Average and generate test cases using Junit. (Please also submit this part of the assignment in your individual GitHub classroom code)
Files are found in repository. Files named Average.java, AverageTest.java 

<img width="589" alt="Screenshot 2025-05-05 at 7 53 53 PM" src="https://github.com/user-attachments/assets/44cb87d0-58f1-4821-8121-a28e60b035ab" />

<img width="728" alt="Screenshot 2025-05-05 at 7 54 16 PM" src="https://github.com/user-attachments/assets/f6cc498b-218f-4d5d-826b-8cd6df3bad04" />

### f. (25 pts) Compile and run the test cases. Record any failures and errors that are reported. Analyze and briefly explain why each of the failures and errors occurs and how you fix them. Correct all the failures and errors until the CUT (Component Under Test) passes all the test cases.

Modifying the Average method by starting the for loop at i = 1, instead of i = 0, results in 3 failures as seen below.
<img width="1470" alt="Screenshot 2025-05-05 at 8 17 44 PM" src="https://github.com/user-attachments/assets/6077cbc0-98fe-4b44-b1e2-483c93e2bedb" />

The failures come from the test cases: testKLessThanLength, testKGreaterThanLength, testKEqualToLength, since the program skips the first element of the array, causing incorrect output.

To fix the failures, we modify the average method to properly begin reading from the first index of the array list. After modification we pass all test cases.
<img width="1470" alt="Screenshot 2025-05-05 at 8 25 58 PM" src="https://github.com/user-attachments/assets/38a63494-d260-4bd4-8aa4-8845e94c3a86" />

### g. (25 pts) Measure the code coverage using a code coverage tools such as EclEmma. Your test case must achieve 100% branch coverage.

<img width="1470" alt="Screenshot 2025-05-05 at 10 23 30 PM" src="https://github.com/user-attachments/assets/569feaa7-f010-4ecc-bf21-0a3138158c87" />

<img width="1470" alt="Screenshot 2025-05-05 at 10 24 24 PM" src="https://github.com/user-attachments/assets/7ed6cf53-3321-49ee-a41e-8d1626b06375" />
