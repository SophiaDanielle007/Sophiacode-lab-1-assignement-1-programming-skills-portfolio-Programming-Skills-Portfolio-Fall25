## Exercise 4: Primitive Quiz - 30 Marks

In this exercise, you'll create a simple program that asks the user a question, evaluates their answer, and provides feedback.

### Steps:
1. Write a program that asks the user "What is the capital of France?" and waits for their response.
2. If the user's answer is correct (i.e., "Paris"), the program should print a message saying the answer is correct.
3. If the answer is incorrect, the program should print a message saying the answer is wrong.

### Advanced Requirements:
Ignore Capitalization: Modify your program to accept answers regardless of the capitalization (e.g., "paris", "Paris", and "PaRis" should all be considered correct).
Multiple Questions: Extend the program into a quiz that asks for the capitals of 10 European countries. Provide feedback for each question.

question1=input("What is the capital of France: ")

if question1.casefold() == "Paris".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question2=input("What is the capital of Germany: ")

if question2.casefold() == "Berlin".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question3=input("What is the capital of Italy: ")

if question3.casefold() == "Rome".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question4=input("What is the capital of Spain: ")

if question4.casefold() == "Madrid".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question5=input("What is the capital of United Kingdom: ")

if question5.casefold() == "London".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question6=input("What is the capital of Netherlands: ")

if question6.casefold() == "Amsterdam".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question7=input("What is the capital of Sweden: ")

if question7.casefold() == "Stockholm".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question8=input("What is the capital of Greece: ")

if question8.casefold() == "Athens".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question9=input("What is the capital of Portugal: ")

if question9.casefold() == "Lisbon".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()


question10=input("What is the capital of Norway: ")

if question10.casefold() == "Oslo".casefold():
    print("The answer is correct")
else:
    print("The answer is wrong")
print()