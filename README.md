# VIP-5

# Count Multiples
Write a program that takes three integers as input: low, high, and x. The program then outputs the number of multiples of x between low and high inclusive.

Ex: If the input is:

1
10
2
the output is:

5
Hint: Use the % operator to determine if a number is a multiple of x. Use a for loop to test each number between low and high.

# Countdown until Matching Digits
Write a program that takes in an integer in the range 11-100 as input. The output is a countdown starting from the integer, and stopping when both output digits are identical.

Ex: If the input is:

93
the output is:

93
92
91
90
89
88
Ex: If the input is:

11
the output is:

11
Ex: If the input is:

9
or any value not between 11 and 100 (inclusive), the output is:

Input must be 11-100
Use a while loop. Compare the digits; do not write a large if-else for all possible same-digit numbers (11, 22, 33, …, 99), as that approach would be cumbersome for larger ranges.

# Find Largest Number
Write a program that repeatedly reads in integers until a negative integer is read. The program also keeps track of the largest integer that has been read so far and outputs the largest integer at the end.

Ex: If the input is:

2
77
17
4
-1
the output is:

77
Assume a user will enter at least one non-negative integer.

# Hailstone Sequence
Given a positive integer n, the following rules will always create a sequence that ends with 1, called the hailstone sequence:

If n is even, divide it by 2
If n is odd, multiply it by 3 and add 1 (i.e. 3n +1)
Continue until n is 1
Write a program that reads an integer as input and prints the hailstone sequence starting with the integer entered. Format the output so that ten integers, each separated by a tab character (\t), are printed per line.

The output format can be achieved as follows:
print(n, end='\t')

Ex: If the input is:

25
the output is:

25   76   38   19   58   29   88   44   22   11 
34   17   52   26   13   40   20   10   5    16 
8    4    2    1

# Months until Payoff

Write a program that reads a loan amount, payment amount, and interest rate as inputs. All values are floats. Your code must output the number of payments required until the loan is paid.

Interest is added to current balance before a payment is applied. Ex: If current balance is $100.00, the interest rate is 0.02, and the payment is $25 dollars, the first payment is calculated as follows:

Initial balance is given.

Initial balance = $100
Interest is applied to initial balance.

Post-interest balance = $100*1.02 = $102
Payment is applied to post-interest balance.

Post-payment balance = $102-$25 = $77
$77 now becomes the new initial balance, and the calculations are repeated until no more money is owed.

Output the number of payments in the format below. Ex: If the input is:

1000.0
50.0
0.03
the output is:

31 payments
Ex: If the input is:

50.0
100.0
0.02
the output is:

1 payment
