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

### Wednessday January 14
Today I cleaned the data of "countries" that are not on my World Map. (e.g.: "Western Europe)

### Thursday January 15
Today I found out that drawing thicker lines between countries makes the visualisation a LOT slower. This is a shame because the lines between countries that are colored in the same color are not clearly visible. 
I also made two scaling functions: one that scales per quantile of the data and one that scales per fraction of the max value of the data. 
![](https://raw.githubusercontent.com/Alixdo/chocofair/master/Images/snapshot15janQuant.png)
![](https://raw.githubusercontent.com/Alixdo/chocofair/master/Images/snapshot15janFrac.png)
I also made a python program to make JSON files out of csv files containing graph data, e.a. data in which each country is connected to each country in a way.

### Friday January 16
Today I made the function that colors the map according to matrix data when clicking on a country.
Today I lost a lot of time trying to solve a utf bug in my data and visualisation: C^ote d'Ivoire has a circumflex accent on the first o, which is not accepted by d3.select().

### Saturday January 17
* Finally fixed the C^ote d'Ivoire bug.
* Added all the data to the visualisation and extended the parameter menu of the visualisation. Clicking on 
parameters now triggers the right coloring function with the right data.

### Monday January 19
* Changed the World Map to a more updated one with less bugs.
* Solved the bug that was leading to Australia not beeing surlined when selected: There were multiple svg groups that had the same ID.

### Tuesday January 20
* Fixed a lot of minor bugs due to non-corresponding country names between data and map ID's.
* Started coding the legend.

### Wednessday January 21
* Accidently started some code for an alternative visualisation: I wanted to make the legend so that the difference between fraction and quantiles representation of the data would be clear, but it needs to much space to be clearly visible.

### Thurdsay January 22
* Finished legend
* Changed layout a little

### Friday January 23
* Made interactive title, that changes according to what is beeing visualised
* Improved menu
* Added data value to the tooltip

### Tuesday January 27
* Made a global variable to keep track of which country is selected, so that the user does not have to go back and forth between mondial and national data if he is interested in different datasets of the same country. (Also fixes a previous bug, where the map would recolor according to mondial data when rescaling the browser window.)
* Fixed a bug in the data files ("Lao's Republic")
* Started callback coding where all dataFiles are loaded at the beginning, so that they can be accessed directly to make general information divs about a country when the user clicks on it. 
It took a while to find out the correct way to handle callback coding. 

### Friday January 30
* Fixed callback coding (tricky!)
* Made div that displays info when selecting a country
* Changed color