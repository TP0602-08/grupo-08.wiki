![Build Status](https://api.travis-ci.org/TP0602-08/grupo-08.svg?branch=master)
# (75.10) Técnicas de Diseño - TP1 - 2ºCuat. 2016
## Trabajo Práctico - Nikoli Games
### grupo-08
##Integrantes:
Fatur,Iván     84491  
Gaido,Matías   96592  
Gonzales,Juan  92169  
Liberi,Bruno   90899  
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
<LI><A HREF="#Conclusions"> Conclusions </A>
</UL>

#Statement
<A NAME="statement"></A>
An implementation for a game-generating engine that allows the user to make prototypes of games similar to those on the [Nikoli Magazine] (https://en.wikipedia.org/wiki/Nikoli). This games take place on a grid, where the player analyzes the information given to him and, through mathematical and logical concepts, deduces the solution, therefore completing the squares of the grid with simple shapes (lines, numbers, and colour shades).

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

###**XML References:**
![Sudoku](http://i.imgur.com/Gn82XIJ.png) ![Sudoku Solution](http://i.imgur.com/YDZGFgB.png)
![Kakuro](http://i.imgur.com/hC0J03L.png) ![Kakuro Solution](http://i.imgur.com/ZgSzjiO.png)

##Description of the proposed solution
<A NAME="Description"></A>
The problem domain was initially modeled with these five entities:
Board (mean between specific rules, the serializer and user movement), Cell (represents a square of the grid in the game), Region (representing a set of cells), Rulebook (represents the set of rules), Game (represents the controller the game itself).
These classes are represented with values ​​of an .xml file.

Each of these classes has its own object-deserializer and way of deserializing.

We have implemented two types of specific rules which are those that tend to recur: the sum of the elements of a region (class RulesTotalSumEquals) must be different to a certain value and the rule of non-repeated values ​​(RulesNoRepeatValues), which consists in in that a particular region can not have repeated values, if any of these rules is not met ViolationOfRule that returns a list of cell that violate some rule is released.

In the model we try to implement classes almost always against an interface to follow the open/closed principle.

We try to make the code as extensible and abstract as possible, but in certain implementations, as part of the view, we do it very difficult so use inheritance.

We also use the patterns well defined as the factory (class RuleBookFactory) that make us a set of rules for the game and implementations of Cell and VisitorOfCell interfaces that meet the visitor pattern for which a particular rule visit a cell board specified and takes its value.

The strategy of the solution is to try to make the code as extensible and abstract possible to adapt easily to new changes.

Instead of using class inherited try to take the same behavior in this type of game, and deploy them to try to make a universal gaming engine.

##Class diagram
<A NAME="ClassDiagram"></A>
<a href="https://www.draw.io/?state={%22ids%22:[%220B8uwHDL9-1TdQzRyMkRhVnFMejg%22],%22action%22:%22open%22,%22userId%22:%22101780053038015220762%22}#G0B8uwHDL9-1TdQzRyMkRhVnFMejg">The class diagram is here</a>  
As of now, the class diagram is a work in progress and subject to changes as the work continues. The class Game acts as a container for the two main parts of the application model: the Board and the Rulebook.  
The concrete class BoardRectangularWithRegions models the most common board used for these games, which consists of a rectangular grid of cells. We add the concept of regions to bind the rules to a certain group of cells on which they apply, and to simplify the structure of the XML file used to load the game.  
The class Rulebook models the behaviour of the rules of the games, it's instances being created through a factory method, currently implemented as a RulebookCatalog, which is loaded up with all available rules at the game loading stage, and produces concrete parameterized instances of the apropriate rules as the XML file is parsed.  
The Rulebook acts as a service providing, strategizing chain of responsibilities, where the service to provide is the detection of a RuleViolation, and as the proposed player Move is processed by the concrete Rule instances, each applies it's own strategy to try and find a violation of rules.  
At this stage the behaviour of the Rules inspecting the cell contents to find violations of rules is modeled after the visitor pattern, to account for the need of implementing double dispatch to access the contens of different types of cells (which hold different types of data).

<a href="https://www.draw.io/?state=%7B%22ids%22:%5B%220B5L_UPvy4SXBbEZPWDZfVDU1ZUk%22%5D,%22action%22:%22open%22,%22userId%22:%22113754652621261886447%22%7D#G0B5L_UPvy4SXBbEZPWDZfVDU1ZUk">The class diagram for the view/controller is here</a>  

##UML diagram
<A NAME="UMLDiagram"></A>
<a href="https://drive.google.com/open?id=0B9BD8Als8P6NcDZaZmdfdlpZVjQ">The UML diagram is here</a>

##Conclusions
<A NAME="Conclusions"></A>
Initially we try to raise the model with patterns as Decorator for vision and Strategy for logic, but by increasing the level of detail we opted to use patterns to make the engine more abstract and extensible possible games.
So it was decided to use Visitor and Factory.
To serialize objects encountered complications when to extend it to other formats like JSON, so we decided to use only XML.
We believe that by modularizing the serialization of objects in several specific classes helps us meet the criterion of segregation of interfaces and single responsability.
The implementation of the model was very laborious since things felt fast realization always take longer than expected.