### Wednesday January 7
Today I started the basic layout, and inserted the world map. It was copy pasted from http://techslides.com/demos/d3/d3-worldmap-boilerplate.html.

### Thursday January 8
Today I built the basic layout. The hard part lies in aligning the block elements next to each other, since the div containing the world map does not tolerate a lot of css amendments. The world map tends to disappear. To solve this, I am reading the documentation of Bootstrap.

### Friday January 9
Today the basic idea for the visualisation changed a bit, following the feedback of my fellow students. See wiki page 2b. 

### Tuesday January 13
Today I made a python file that converts csv data to useable JSON data. It only works for FAOSTAT data that is organized per country, not from a country to every other country like detailed trade matrices. 
I visualised the value export of cocoa beans per country. I will choose the right colors and color scales later.
![](https://raw.githubusercontent.com/Alixdo/chocofair/master/Images/snapshot13jan.png)
The plan is to do the same tomorrow for detailed trade matrices, so that the vis can be changed when clicking on a country.

### Thursday January 15
Today I found out that drawing thicker lines between countries makes the visualisation a LOT slower. This is a shame because the lines between countries that are colored in the same color are not clearly visible. 
I also made two scaling functions: one that scales per quantile of the data and one that scales per fraction of the max value of the data. 
![](https://raw.githubusercontent.com/Alixdo/chocofair/master/Images/snapshot15janQuant.png)
![](https://raw.githubusercontent.com/Alixdo/chocofair/master/Images/snapshot15janFrac.png)
I also made a python program to make JSON files out of csv files containing graph data, e.a. data in which each country is connected to each country in a way.

### Tuesday January 27
* Made a global variable to keep track of which country is selected, so that the user does not have to go back and forth between mondial and national data if he is interested in different datasets of the same country. (Also fixes a previous bug, where the map would recolor according to mondial data when rescaling the browser window.)
* Fixed a bug in the data files ("Lao's Republic")
* Started callback coding where all dataFiles are loaded at the beginning, so that they can be accessed directly to make general information divs about a country when the user clicks on it. 
It took a while to find out the correct way to handle callback coding. 