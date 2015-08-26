# High-Quality Programming Code – Team Projects
## Overview

You are given a __C# software project__ designed to implement some of the following console-based games:

* Balloon Pops
* Battle Field
* Bulls and Cows
* Game 15
* Hangman
* King Survival
* Labyrinth
* Minesweeper

The project consists of one or more __source code files__, description and is provided here: https://github.com/TelerikAcademy/High-Quality-Code/tree/master/Teamwork.

The name of your team is the same as the project you will start from.

You need to refactor the project in order to __improve its quality__ following the best practices learned in the course “High-Quality Programming Code” and to __implement unit tests__ that ensure that the code has correct behavior.

## Detailed Assignment Description

In order to ensure the high quality of the assigned project you need to fulfill the following tasks:

1. __Perform refactoring of the entire project__ (its directory structure, project files, source code, classes, interfaces, methods, properties, fields and other class members and program members and its programming logic) in order to make the code “high quality” according to the best practices introduced in the course “High-Quality Programming Code”. The obtained refactored code should conform to the following characteristics:
    * __Easy to read, understand and maintain__ – the code should be well structured; should be easy to read and understand, easy to modify and maintain; should follow the concept of self-documenting code; should use good names for classes, methods, variables, and other identifiers; should be consistently formatted following the best formatting practices; should have strong cohesion at all levels (modules, classes, methods, etc.); should have loose coupling between modules, classes, methods, etc.; should follow the best practices of organizing programming logic at all levels (classes, methods, loops, conditional statements and other statements); should follow the best practices for working with variables, data, expressions, constants, control structures, exceptions, comments, etc.
    * All __default StyleCop rules should pass__ without any warning.
    * __Correct behavior__ – the project should fulfill correctly the requirements and to behave correctly in all possible use cases. This means that all bugs or other problems in the project (e.g. performance or usability issues) should be fixed and any unfinished or missing functionality should be completed. The code should be very well tested with properly designed unit tests.
1. __Implement design patterns__ – redesign the project to fulfil 9 of the Software Design patterns
    * __Structural patterns__ – implement __at least 3__ of the structural design patterns (adapter, aggregate, bridge, composite, decorator, extensibility, façade, etc…)
    * __Behavior patterns__ – implement __at least 3__ of the behavioral design patterns (chain of responsibility, command, interpreter, iterator, mediator, observer, etc…)
    * __Creational patterns__ – implement __at least 3__ of the creational design patterns (abstract factory, builder, factory method, singleton, prototype, etc…)
1. __Follow the SOLID and DRY principles__ – Single responsibility, Open/close, Liskov substitution, Interface segregation, Dependency inversion, Don't repeat yourself
    * Redesign the project to fulfil the SOLID and DRY principles – each principle should be implemented at least once
1. __Design and implement unit tests__ covering the entire project functionality. To ensure the project works correctly according to the requirements and behaves correctly in all possible use cases, design and implement unit tests that cover all use cases and the entire program logic. If needed, first redesign the program logic to __make the code testable__. Test the normal expected behavior (correct data) and possible expected failures (incorrect data). Put special attention to the border cases.
    * The code coverage of the unit tests should be at least 90%.
    * Use unit testing framework of your choice (e.g. Visual Studio Team Test, NUnit, MbUnit or other).
    * At least 10 of your tests should use __mocking__ (Moq, JustMock or other).
1. Documentation and comments
    * __Document the refactorings__ you have performed in order to improve the quality of the project. Use English language and follow the sample (see below). The documentation must be in .md (GitHub Markdown) format.
    * Document all public members and classes using __XML documentation__ within the code and generate __CHM documentation__.
    * Add __code comments__ where appropriate
1. __Add new functionalities__ to the game. The more functionalities you add the more points you will get.
    * Follow all principles and unit test you new game functionalities.

## Deliverables

1. The __original source code__ (project files, .cs files) without executables (in folder /before/).
1. The __refactored source code__ (project files, .cs files) without executables (in folder /src/).
1. The __unit tests – source code__ (project files, .cs files) without executables (in folder /tests/).
1. The __refactoring documentation__. (README.md file)

## Team Work Requirements

* Obligatory use Git as source code repository and __GitHub__ (http://github.com) as project hosting and team collaboration environment. SVN or TFS are __NOT__ allowed for this project.
    * Take advantage of the GitHub issues for project management
* __Each team member__ should have contributions to the project and __commits in the source control repository in 7 different days__. We acknowledge that this requirement seems a bit unnatural, but we want to track __how the team collaborates over the time__ and that the __project is developed incrementally__, not in the “last minute”.

## Other Requirements

* Every team member should send the project in the students system http://telerikacademy.com.
    * Pack the project deliverables in a __single ZIP archive__.
    * Be sure to avoid including large unused files in the archives (e.g. compilation binaries).
    * Your archive should be up to 8 MB.
    * Each team member should submit the same archive as a homework.
* Be prepared as a team to __defend your project__ in front of the course lecturers. You should be able to explain what refactorings have been performed and why. The documentation will definitely help you. Be prepared to __demonstrate how the unit tests cover the project’s functionality__. Preferably bring your own laptop to reduce the effort to setup your development environment and project workspace.
* Be prepared to __explain the used patterns and SOLID principles__.
* Be prepared to __show the commit logs__ from the source control system to demonstrate how the project development efforts are shared between the team members and over the time.

## Discussion Forum

* You can freely discuss the course projects and ask questions in the official discussion forum of the course: https://telerikacademy.com/Forum/Category/19/c#-qpc

## Sample Refactoring Documentation for Project “Game 15”

1.  Redesigned the project structure: Team “…”
     * Renamed the project to Game-15.
     * Renamed the main class Program to GameFifteen.
     * Extracted each class in a separate file with a good name: GameFifteen.cs, Board.cs, Point.cs.
     * …
1.  Reformatted the source code:

     * Removed all unneeded empty lines, e.g. in the method PlayGame().
     * Inserted empty lines between the methods. 
     * Split the lines containing several statements into several simple lines, e.g.:

### Before:

  if (input\[i\] != ' ') break;

### After:

  if (input\[i\] != ' ')
   {
      break;
   }

      * Formatted the curly braces { and } according to the best practices for the C# language.
      * Put { and } after all conditionals and loops (when missing).
      * Character casing: variables and fields made __camelCase__; types and methods made __PascalCase__.
      * Formatted all other elements of the source code according to the best practices introduced in the course “High-Quality Programming Code”.
      * …

1.  Renamed variables:
     * In class Fifteen: number to numberOfMoves.
     * In Main(string\[\] args): g to gameFifteen.
1.  Introduced constants:
     * GAME\_BOARD\_SIZE = 4
     * SCORE\_BOARD\_SIZE = 5.
1.  Extracted the method GenerateRandomGame() from the method Main().
1.  Introduced class ScoreBoard and moved all related functionality in it.
1.  Moved method GenerateRandomNumber(int start, int end) to separate class RandomUtils.
1.  …