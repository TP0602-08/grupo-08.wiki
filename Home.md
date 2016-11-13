![Build Status](https://api.travis-ci.org/TP0602-08/grupo-08.svg?branch=master)
# (75.10) Técnicas de Diseño - TP1 - 2ºCuat. 2016
## Trabajo Práctico - Nikoli Games
### grupo-08
##Integrantes:
Fatur,Iván     84491  
Liberini,Bruno 90899  
Riarte,Marcos  84714  
Rogica,Nicolás 94107  

##Ayudante: 
Montaldo,Diego

##Delivery schedule
September 29th   First delivery  
October   20th   Second Delivery  
November  10th   Third Delivery  

##Table of contents 
<UL type = square>
<LI><A HREF="#statement"> Statement </A>
<LI><A HREF="#Description"> Description of the proposed solution </A>
<LI><A HREF="#ClassDiagram"> Class diagram </A>
<LI><A HREF="#UMLDiagram"> UML diagram </A>
<LI><A HREF="#SecuendceDiagram"> Secuence diagram </A>
<LI><A HREF="#Metrics"> Metrics </A>
<LI><A HREF="#Conclusions"> Conclusions </A>
</UL>

#Statement
<A NAME="statement"></A>
An implementation for a game-generating engine that allows the user to make prototypes of games similar to those on the [Nikoli Magazine] (https://en.wikipedia.org/wiki/Nikoli). This games take place on a grid, where the player analyzes the information given to him and, through mathematical and logical concepts, deduces the solution, therefore completing the squares of the grid with simple shapes (lines, numbers, and colour shades). Added to the possibility of mixing rules from different games (or adding completely new rules) is the functionality to undo player moves, read a list of moves from a file, and output the result of moves to a file.

###**Tools to use:**
- [x] Java >= 1.8
- [x] IntelliJ
- [x] Gradle >= 2.6
- [x] JUnit >= 4.11
- [x] Travis CI
- [x] Checkstyle
- [x] Findbugs
- [x] PMD
- [x] Github
- [x] Metrics Reloaded

We are implements four games : Sudoku,Kakuro,NoriNori,InshinoHena and GogikenNaname.
Here are some examples of how each one is played:

Sudoku example

![SudokuInitialBoardExamples](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/SudokuExample.gif)

Initial board

![SudokuResolvedExamples](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/SudokuExampleResolve.gif)

Resolved Sudoku

##Rules:
The goal of Sudoku is to fill in all empty boxes with numbers from 1 to 9 (only one number in each box) according to these instructions:
A number can only appear once in each row:
A number can only appear once in each column:
A number can only appear once in each region:
It can be summarized in that a number can only appear once in each row, column and region.

Kakuro Example

![KakuroInitialBoardExamples](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/kakuroExample1.png)


Initial board

![KakuroInitialBoardResolved](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/kakuro%20resolved.png)

Kakuro solved

InshiNoHeya Example

![InshiNoHeyaExampleResolved](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/InshiNoHeyaExample.png)

##Rules:
Kakuro puzzles resemble crosswords which use numbers instead of words. The aim of the game is to fill all the blank squares in the grid with only the numbers 1-9 so that the numbers you enter add up to the corresponding clues. When the grid is filled, the puzzle is complete.

NoriNori Example

![NoriNoriExample](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/NoriNOri.png)

##Rules:

Place blocks in twos in consecutive black squares.
Each area surrounded by bold lines must contain two black squares.

GogikenNaname Example

![GogikenNaname](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/gogikenNanameExamples.png)


##Rules:

The objective is to draw diagonal lines in each cell of the grid, such that the number in each circle equals the number of lines extending from that circle. Additionally, it is forbidden for the diagonal lines to form an enclosed loop.

Initial Boards in our games:
Sudoku
![SudokuInitialBoard](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/intialsudoku.png)

Kakuro
![KakuroInitialBoard](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/kakuroInitialBoard.png)

InshiNoHeya
![InshiNoHeya initialBoard](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/Inshinoheya.png)

Norinori
![NorinoriInitialBoard](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/norinoriInitialBoard.png)

##Description of the proposed solution
<A NAME="Description"></A>
The main classes of the model are "Game" which represents an instance of a "Board" with the associated "Rulebook". The "Board" is made up of "Cells" which contain a specific type of value, according to the kind of game that is being played. The "Rulebook" consists of a series of "Rules" which determine whether a players "Move" leaves the "Board" in a valid state or not. "Rules" are applied on "Regions" which consist of groups of "Cells", and when a "Move" is determined to be not valid, an instance of a "ViolationOfRule" is generated, in order to notify the player.

A "Game" can be completely deserialized from an XML file, through the use of the implemented corresponding deserializer methods, which are laid out in independent classes for each entity. Several examples of the XML layout are provided which make it really easy for the user to create new variants of the provided games.

Also, a list of game moves can be deserialized from a json file, and applied to the board, producing another json file as output, which indicated the board state after each move has been applied.

##Class diagram
<A NAME="ClassDiagram"></A>
<a href="https://www.draw.io/?state={%22ids%22:[%220B8uwHDL9-1TdQzRyMkRhVnFMejg%22],%22action%22:%22open%22,%22userId%22:%22101780053038015220762%22}#G0B8uwHDL9-1TdQzRyMkRhVnFMejg">The class diagram is here</a>  
The Game class acts as a container for the two main parts of the application model: the Board and the Rulebook.  
The Board class models the most common board used for these games, which consists of a rectangular grid of cells. We add the concept of regions to bind the rules to a certain group of cells on which they apply, and to simplify the structure of the XML file used to load the game which would otherwise need to state the cells on which each rule applies for each rule. With regions, the user simply defines a region by stating the cells that compose it, and the references the region by its given name. 
The class Rulebook models the behaviour of the rules of the games, it's instances being created through a factory method, currently implemented as a RulebookCatalog, which is loaded up with all available rules at the game loading stage, and produces concrete parameterized instances of the apropriate rules as the XML file is parsed.  
The Rulebook acts as a service providing, strategizing chain of responsibilities, where the service to provides is the detection of a RuleViolation, and as the proposed player Move is processed by the concrete Rule instances, each applies it's own strategy to try and find a violation of rule.  
The behaviour of the Rules inspecting the cell contents to find violations of rules is modeled after the visitor pattern, to account for the need of implementing double dispatch to access the cotens of different types of cells (which hold different types of data).
<a href="http://imgur.com/a/sAXKu">The class diagram for the view/controller is here</a> 

#Metrics
<A NAME="Metrics"></A>

Here we show some of the metrics we use in the project using the metrics reloaded for IntelliJ plugin.
Initially we see line code metrics

###LineCodeMetrics
Pakage metrics

![PakageMetrics](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/LineCodeMetrics1.png)


Module metrics 

![ModuleMetrics](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/LineCodeMetrics2.png)

File type metrics

![FileTypeMetrics](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/LineCodeMetris3.png)

Project metrics 

![FileTypeMetrics](https://github.com/TP0602-08/grupo-08/blob/development/src/Images/LineCodeMetris4.png)


#Conclusions

Initially we propose the solution with Visitor patron using a double dispatch to obtain the values ​​of the cell and send it to the different implemented rules. We also use the factory patron to create different rules.
As the requirements grow and when we add new games we observe that our models are quite extensible since we do not have to make big changes in the structure to be able to implement the new games.
We also see some favorable metrics, in terms of code lines and tests, which tells us that our code is well developed.
As an anecdotal data we can comment that the metrics of complexity and dependencies are not only encouraging, as the model grows dependencies over some classes and / or interfaces.
We believe that by modularizing the serialization of objects into several specific classes, it helps us to meet the criteria of segregation of interfaces and single responsibility.
The implementation of the model was very laborious since things that were estimated of rapid realization always take longer than expected.