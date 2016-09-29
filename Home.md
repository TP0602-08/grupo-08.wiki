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

Delivery schedule
September 29th   First delivery
October   20th   Second Delivery
November  10th   Third Delivery

$(function () {
  var toc = $("<ul>").css("margin-bottom", "20px !important");
  $("div.main div.wikistyle h2").each(function() {
    var id = $(this).text().replace(/\s+/g, "_").replace(/[^0-9a-zA-Z_.-]/g, "")
    $(this).attr("id", id)
    toc.append(
      $("<li>").append($("<b>").append($("<a>").attr("href", "#" + id).text($(this).text())))
    )
  });
  $("div.wikistyle").prepend(toc).prepend($("<h2>").text("Table of Contents"));
})

Statement
An implementation for a game generating engine that allows the user to make prototypes of games similar to those on the [Nikoli Magazine] (https://en.wikipedia.org/wiki/Nikoli). This game take place on a grid, where the player analyzes the information given to him and, through mathematical and logical concepts, deduces the solution, therefore completing the squares of the grid with simple shapes (lines, numbers, and colour shades).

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

Table of contents 