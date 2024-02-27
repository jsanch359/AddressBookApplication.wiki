# Section A: Description - give a detailed description of how your system works including:
# A.1)State of System: a description of what parts are or are not working ---give details. If your system is NOT working and you do not show screenshots of how it is failing and show you have through screen shots tried to insert breakpoints and done debugging you will have points taken off.

The state that my system is in is perfect. I have made final touches to the remove method that was at one point not working properly. At first, the removeEntry method did not remove the entry based on the last name. I finally was able to figure out the problem by creating test to see what was going on in my system. Now the removeEntry method is working. All other methods are working perfectly with each method working as intended. The interface is also similar to the sample, but not quite similar. The placement of certain topics are moved, but still presents the information clearly. 

# A.2)List of Classes: with brief desciption of purpose, discuss any data structures/algorithms used their efficiency in relation to the main operations of our menu - loading, addition, removal, find, listing, saving. Use O(n) terminonlogy where n is the number of entries.

- AddressEntry: Deals with a single entry by setting up its variables and retrieving said variables
> The Big O of this class will be O(1) because most of the methods on here are getters and setters that does not have to search through the list
- AddresBook: Deals with containing the list and making sure the list is having entries being removed, sorted, and added.
> The Big O of this class would be O(n) due to how I searched through the list one at a time
- Menu: This helps display the information from our interface
> The Big O of this class would be O(n) because of the remove function that searches throughout the list
- AddressBookApplication: This is our my main class that start the whole system
> The Big O of this class would be O(1) because it calls the function in my code



# Section B: JavaDoc URL: Posting of JavaDoc code to your server account. Turn in URL to website. Every class, its variables and methods MUST be documented/described --not just listed.
# Section C: UML/Design: contains the following
# # C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.

![UML Project 1](https://github.com/jsanch359/AddressBookApplication/assets/73009308/10a66a88-9eb6-416a-a447-3c47e327651a)

# Section D: Working Screenshots: screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:
# D.1) Work Instance 1: Read in entries from data file followed by listing. The data file must contain a minimum of 5 addresses. Show output screenshot and also show corresponding contents of data file
![Text file screenshot](https://github.com/jsanch359/AddressBookApplication/assets/73009308/e9265931-8514-4e1c-9590-1d1d68f285bc)

![Output Screen shot part 1](https://github.com/jsanch359/AddressBookApplication/assets/73009308/a6b8a237-a8dd-4d61-8bdd-3e448773cfee)

# D.2) Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing
Show result of a new listing 
to standard output
![Screenshot output part 2](https://github.com/jsanch359/AddressBookApplication/assets/73009308/b1180435-438f-4b08-ab47-072ab838e8a4)

# D.3) Work Intsance 3: immediately folllowing D.2 do a removal of a entry followed by a listing
![Screenshot 4](https://github.com/jsanch359/AddressBookApplication/assets/73009308/16361ffc-bf57-4439-b404-477d5c0af79e)


# D.4) Work Instance 4: immediately following D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.
Place screenshots of each find here.
![Screenshot 5](https://github.com/jsanch359/AddressBookApplication/assets/73009308/49a4adff-c019-43a5-8bf1-343ca3e0b2dc)

![Screenshot 6](https://github.com/jsanch359/AddressBookApplication/assets/73009308/634a8a5c-fc8a-42a4-886b-be00704ae29c)


# Section E: Commit Hisotry[ Screen shots showing the GitHub repository commit](http://borg.csueastbay.edu/~grewe/CS401/Projects/GIthubCommits.html)s,[ Show Code tree](http://borg.csueastbay.edu/~grewe/CS401/Projects/CodeTree.html)

![Commit History Project 1](https://github.com/jsanch359/AddressBookApplication/assets/73009308/f69a5eb9-29e7-466d-a0fe-1ce24d51a87f)

![OctoTree Project 1](https://github.com/jsanch359/AddressBookApplication/assets/73009308/d2985619-79f5-4b89-a4d5-0632465049ca)

# Section F: Demonstrate ProjectCreate YouTUBE video and give link in this section - The video must have clearly visible screen and text AND must include audio. You need to actively run your code and step through the steps discussed in D.1- D.4 which will show the full use of the program.
https://youtu.be/2mf5QyZdZTE




















