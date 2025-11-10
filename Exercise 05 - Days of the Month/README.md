## Exercise 5: Days of the Month - 30 Marks

Write a program that tells a user how many days there are in a specific month. Use a dictionary to map the month numbers (1-12) to the number of days in each month.

### Instructions:
1. Create a Dictionary: Define a dictionary where the keys are month numbers and the values are the number of days in those months.
2. Input Handling: Ask the user to input the month number.
3. Check and Output: Use an if-else statement to check if the input is valid and print the number of days in the corresponding month.

### Advanced Requirement:
Leap Year Adjustment: Modify the program to account for leap years. For February, ask the user if the year is a leap year and adjust the number of days accordingly.

my_dictionary={
    1:31,
    2:[28,29],
    3:31,
    4:30,
    5:31,
    6:30,
    7:31,
    8:31,
    9:30,
    10:31,
    11:30,
    12:31
}

month=int(input("Number of the Month: "))
if month ==1:
    print(my_dictionary[1])
elif month ==2:
    leap=input("Is it a leap year? ")
    if leap.casefold() == "yes".casefold():
        print(my_dictionary[2][1])
    else:
        print(my_dictionary[2][0])
elif month ==3:
    print(my_dictionary[3])
elif month ==4:
    print(my_dictionary[4])
elif month ==5:
    print(my_dictionary[5])
elif month ==6:
    print(my_dictionary[6])
elif month ==7:
    print(my_dictionary[7])
elif month ==8:
    print(my_dictionary[8])
elif month ==9:
    print(my_dictionary[9])
elif month ==10:
    print(my_dictionary[10])
elif month ==11:
    print(my_dictionary[11])
elif month ==12:
    print(my_dictionary[12])
