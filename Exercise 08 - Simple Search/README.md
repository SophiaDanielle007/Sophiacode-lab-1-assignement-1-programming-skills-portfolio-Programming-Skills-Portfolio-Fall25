## Exercise 8: Simple Search - 30 Marks

Write a program that searches for a specific string within a list of strings. The list is initialized with specific names ("Jake" "Zac", "Ian", "Ron", "Sam", "Dave"). , and your task is to search for "Sam".

names=["Jake", "Zac", "Ian", "Ron", "Sam", "Dave"]
casefolded_names=[items.casefold() for items in names]

print("sam" in casefolded_names)

### Optional Requirements:
1. Allow the user to input the search term instead of using a predefined value.
2. Implement the search functionality based on user input.

search=input("Enter a name: ")

if search.casefold() in casefolded_names:
    print(f"The name {search} is in the list")
else:
    print(f"The name {search} is not in the list")
