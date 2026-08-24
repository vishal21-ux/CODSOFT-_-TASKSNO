1. 💳 ATM Interface
Description

The ATM Interface is a Java Swing desktop application that simulates basic ATM banking operations.

The application allows a user to interact with a virtual bank account through a graphical ATM interface.

The main operations are:

Deposit money
Withdraw money
Check account balance
Validate transaction amounts
Display transaction results
Handle insufficient balance
Clear input
Exit the application
Main Features
💰 Deposit

Users can enter an amount and deposit it into their bank account.

The application validates that:

The amount is numeric.
The amount is greater than zero.
Empty input is rejected.

After a successful deposit, the account balance is updated.

💸 Withdrawal

Users can withdraw money from their account.

The application checks whether sufficient funds are available before processing the transaction.

For example:

Balance: $5,000

Withdrawal: $1,000

Remaining Balance: $4,000

If the user attempts to withdraw more than the available balance, the transaction is rejected.

💵 Check Balance

Users can view their current account balance at any time.

🛡️ Input Validation

The application handles:

Empty input
Non-numeric input
Zero amounts
Negative amounts
Insufficient balance
🖥️ Graphical Interface

The application uses Java Swing components such as:

JFrame
JPanel
JLabel
JButton
JTextField
JOptionPane
Architecture
Main
  |
  v
ATMFrame
  |
  v
ATM
  |
  v
BankAccount
Main Components

BankAccount

Responsible for:

Maintaining account balance
Depositing money
Withdrawing money
Returning balance

ATM

Responsible for:

Connecting the ATM interface with the bank account
Performing ATM operations

ATMFrame

Responsible for:

GUI
User interaction
Input validation
Transaction messages

Main

Responsible for starting the application.

Run the Project
cd ATM_INTERFACE
mvn clean test
mvn exec:java
2. ⏱️ Quiz Application With Timer
Description

The Quiz Application With Timer is an interactive Java Swing desktop application that presents multiple-choice questions to the user.

Each question has a 15-second timer. The user must select an answer and submit it before the timer expires.

The application calculates the final score and provides a detailed result summary.

Main Features
📝 Multiple-Choice Questions

The application contains 10 computer-science-related questions.

Each question contains:

Question text
Multiple options
Correct answer

Only one option can be selected at a time.

⏱️ Per-Question Timer

Each question has a:

15 seconds

time limit.

The timer:

Starts when the question appears.
Counts down every second.
Resets for the next question.
Stops when an answer is submitted.
Automatically handles the question when time expires.

The timer is implemented using:

javax.swing.Timer
✅ Answer Submission

The user selects an answer and clicks:

SUBMIT ANSWER

The application checks whether the answer is correct.

If no answer is selected, the application displays an appropriate validation message.

📊 Score Calculation

The application tracks:

Correct answers
Incorrect answers
Unanswered questions
Total score

Example:

Final Score: 7 / 10

Correct: 7
Incorrect: 2
Unanswered: 1
📋 Result Summary

After completing the quiz, the application displays a detailed summary of each question.

Example:

Question 1
Your Answer: Object-Oriented Programming
Correct Answer: Object-Oriented Programming
Result: CORRECT

The result section is scrollable so that all questions can be reviewed.

🔄 Quiz Restart

After completing the quiz, users can restart and take the quiz again.

The score and question state are reset appropriately.

Architecture
Main
  |
  v
QuizFrame
  |
  v
Quiz
  |
  v
Question
  |
  v
QuizResult
Main Components

Question

Stores:

Question text
Answer options
Correct answer

Quiz

Manages:

Current question
Score
Correct answers
Incorrect answers
Unanswered questions
Answer processing

QuizResult

Stores final quiz statistics.

QuizFrame

Handles:

GUI
Timer
Radio buttons
Answer submission
Result screen

Main

Starts the Swing application.

Run the Project
cd QUIZ_APPLICATION_WITH_TIMER
mvn clean test
mvn exec:java
3. 🎯 Number Game
Description

The Number Game is a Java Swing desktop application where the user attempts to guess a randomly generated number.

The default game generates a number between:

1 - 100

The user has a maximum of:

7 attempts

The application provides feedback after every valid guess.

Main Features
🎲 Random Number Generation

At the beginning of every round, the application generates a new random number.

The number is generated within the configured range.

Minimum: 1
Maximum: 100

A new target number is generated for every round.

🔢 User Guess

The user enters a number using the GUI input field.

The application validates the input before processing it.

⬆️ Too High

If the user's guess is greater than the target:

TOO HIGH!

Try a lower number.
⬇️ Too Low

If the user's guess is less than the target:

TOO LOW!

Try a higher number.
🎉 Correct Guess

If the user guesses correctly:

CORRECT!

Congratulations!
You guessed the number!

The round ends and the score is calculated.

🚫 Attempt Limit

The default maximum number of attempts is:

7

Only valid guesses consume an attempt.

Invalid inputs such as:

abc
empty input
10.5
0
101

do not consume an attempt.

🏆 Score Calculation

The scoring system rewards users for guessing the number using fewer attempts.

The current scoring formula is:

Score = 100 + ((7 - AttemptsUsed) × 10)

For example:

Attempts Used: 4

Score = 100 + ((7 - 4) × 10)

Score = 130

If the user fails to guess the number within the allowed attempts:

Round Score = 0
🔄 Multiple Rounds

Users can play multiple rounds.

The application maintains:

Total score
Rounds played
Rounds won

When a new round starts:

A new random number is generated.
Attempts are reset.
Guess history is cleared.

The total score remains available across rounds.

📜 Guess History

The application maintains a history of valid guesses.

Example:

GUESS HISTORY

50 → TOO LOW
80 → TOO HIGH
70 → TOO LOW
73 → CORRECT
📈 Statistics

The application displays:

Score
Rounds Played
Rounds Won

Optionally, a win rate can also be displayed.

Architecture
Main
  |
  v
NumberGameFrame
  |
  v
NumberGame
  |
  v
GameResult
Main Components

NumberGame

Responsible for:

Random number generation
Guess comparison
Attempt tracking
Score calculation
Round management

GameResult

Stores information about the completed round.

NumberGameFrame

Handles:

GUI
User input
Feedback
Guess history
Statistics

Main

Starts the application.

Run the Project
cd NUMBER_GAME
mvn clean test
mvn exec:java
🧪 Testing

All projects include unit tests using JUnit 5.

Testing focuses on verifying the core business logic independently from the graphical interface.

Run tests for an individual project using:

mvn clean test

A successful test execution should report that all tests passed.

🧪 Testing Coverage
ATM Interface

Tests cover:

Initial account balance
Successful deposits
Invalid deposits
Successful withdrawals
Insufficient balance
Invalid withdrawals
Balance updates
Multiple transactions
Quiz Application

Tests cover:

Question creation
Question options
Correct answer validation
Correct answer scoring
Incorrect answer handling
Unanswered questions
Score calculation
Question progression
Result statistics
Number Game

Tests cover:

Random number range
Correct guesses
Too-high guesses
Too-low guesses
Attempt tracking
Maximum attempts
Game-over state
Score calculation
Multiple rounds
Round statistics
Game reset
🧱 Object-Oriented Programming Concepts

These projects demonstrate important Java OOP concepts.

Encapsulation

Important data is kept inside classes using private fields.

For example:

private double balance;

The data is accessed through appropriate methods rather than being directly modified.

Abstraction

Each class has a specific responsibility.

For example:

BankAccount → Account operations
ATM         → ATM operations
Quiz        → Quiz logic
Question    → Question data
NumberGame  → Game logic
Classes and Objects

Each project uses multiple classes that work together to create the complete application.

Constructors

Constructors are used to initialize objects with required data.

Enums

Enums can be used for clearly defined states such as:

TOO_LOW
TOO_HIGH
CORRECT
Collections

Collections such as lists are used for:

Quiz questions
Answer options
Guess history
Result information
Separation of Concerns

Business logic is kept separate from GUI logic wherever possible.

This makes the applications easier to:

Understand
Test
Maintain
Extend
🖥️ GUI Development

All three applications use Java Swing for their graphical user interfaces.

Common Swing components include:

JFrame
JPanel
JLabel
JButton
JTextField
JRadioButton
ButtonGroup
JOptionPane
JProgressBar
JScrollPane

The applications use layout managers rather than relying entirely on fixed coordinates.

This helps maintain a cleaner and more maintainable GUI structure.

🔐 Input Validation

Input validation is an important part of all projects.

The applications handle common invalid-input situations such as:

Empty fields
Non-numeric values
Negative numbers
Zero values
Invalid ranges
Insufficient balance
No selected quiz answer
Invalid guesses

The goal is to prevent the application from crashing due to normal user mistakes.

📦 Maven

Each project is an independent Maven project.

Maven is used for:

Dependency management
Compilation
Unit testing
Project lifecycle management

The common project commands are:

mvn clean
mvn test
mvn clean test

For applications configured with the Maven Exec Plugin:

mvn exec:java
▶️ General Setup
Prerequisites

Install:

Java JDK 17 or later
Apache Maven
Git
A Java IDE such as:
IntelliJ IDEA
Eclipse
VS Code

Verify Java:

java -version

Verify Maven:

mvn -version
🚀 Running a Project

Clone the repository:

git clone <repository-url>

Navigate into the repository:

cd CODSOFT-Java-Projects

Choose a project.

For example:

cd NUMBER_GAME

Run tests:

mvn clean test

Run the application:

mvn exec:java

The same process can be used for the other projects.

📋 CODSOFT Task Mapping
CODSOFT Task	Project	Main Requirement
Task 1	Number Game	Random number guessing
Task 3	ATM Interface	ATM banking operations
Task 4	Quiz Application With Timer	Timed multiple-choice quiz
🎓 Learning Outcomes

Through these projects, the following concepts are demonstrated:

Java programming
Object-Oriented Programming
GUI development
Java Swing
Event handling
Input validation
Exception handling
Random number generation
Collections
Timer implementation
Score calculation
State management
Unit testing
Maven project management
Separation of business logic and presentation logic

These projects demonstrate how Java can be used to create complete interactive desktop applications rather than simple console programs.

🔄 Future Improvements

The applications can be extended with additional features.

ATM Interface

Possible future enhancements:

PIN authentication
Multiple bank accounts
Transaction history
Account transfer
Receipt generation
Database integration
User login
Admin interface
Quiz Application

Possible future enhancements:

Question categories
Difficulty levels
Randomized questions
Randomized answer options
High-score system
Database storage
User accounts
Sound effects
Progress tracking
Different timer settings
Number Game

Possible future enhancements:

Difficulty levels
Custom number ranges
Leaderboard
Persistent high scores
Sound effects
Hints
Advanced statistics
Player profiles
Database-backed score history
📊 Project Comparison
Feature	ATM	Quiz	Number Game
Java	✅	✅	✅
Swing GUI	✅	✅	✅
Maven	✅	✅	✅
JUnit 5	✅	✅	✅
OOP	✅	✅	✅
Input Validation	✅	✅	✅
Multiple Operations/Rounds	✅	✅	✅
Score System	—	✅	✅
Timer	—	✅	—
Random Generation	—	—	✅
Result Summary	—	✅	✅
📌 Important Notes

Each project is designed to run independently.

The projects do not require:

A database
Internet connection
External API
Backend server

They are intended to demonstrate core Java programming and desktop application development concepts.

🏁 Conclusion

This repository contains three complete Java desktop applications developed for CODSOFT tasks.

The projects demonstrate practical implementation of:

Java
   ↓
Object-Oriented Programming
   ↓
Java Swing
   ↓
User Interaction
   ↓
Input Validation
   ↓
Business Logic
   ↓
Unit Testing
   ↓
Maven

The repository provides examples of how different programming concepts can be combined to create functional, interactive, and maintainable Java applications.

👨‍💻 Projects
💳 ATM Interface

Open ATM Interface

⏱️ Quiz Application With Timer

Open Quiz Application With Timer

🎯 Number Game

Open Number Game
