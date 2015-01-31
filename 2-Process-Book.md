# Chocofair visualisation
A visualisation of import and export of cocoa beans and chocolate bars worldwide
by Alix Dodu

## Reasons
There are two good reasons to make a visualisation about cocoa and chocolate. The first one is that it is very g
ood. The second one is less joyfull: cocoa farmers tend to have very poor economic situations (http://www.tonyschocolonely.com/en/our-mission/whats-happening/) , and often don't know what a chocolate bar is (https://www.youtube.com/watch?v=zEN4hcZutO0). That is why gaining more insight in the data on cocoa production and cocoa and chocolate trade is important. 

## Visualisation
In this visualisation, ten datasets containing data per country can be visualised by choosing parameters in the menu on the left: the production of cocoa beans, the amount of money cocoa farmers receive on average for their cocoa beans, the import and export quantities of cocoa beans, the import and export values of cocoa beans, the import and export quantities of chocolate products (chocolate bars and chocolate based treats) and the import and export values of chocolate products. The World Map is then colored according to a color scheme according to the data.

Eight more datasets can be visualised when clicking on countries: the trade matrices of import/export quantities/values of cocoa beans/chocolate products. The parameters chosen in the menu decides which dataset is showed. Only the matrix data corresponding to the selected country is showed. E.g., when cocoa beans, export and quantity are chosen, and the user clicks on Ivory Coast, the countries to which Ivory Coast exports are colored according to a color scheme.

The color scheme divides the data in five groups, which are colored in shades of brown. The color was chosen for obivious reasons. Altough dividing the data in five leads to loss off information, more data groups would probably be hard to encode efficiently, as the human eye can not dicern colors that are not very different properly. There are two options for the color scheme: fractions and quantiles. Fractions divides the data according to the highest data value in the dataset beeing showned. Quantiles divides the data according to the number of datapoints in the dataset beeing showned. 

The title above the visualisation changes in function of the data beeing showned, so that the user knows what's going on. A tooltip shows the exact data number when hovering over a country. When a country is selected, all the availabel data on this country is showed in a div left under. 

## Programming
The code uses d3; queue to load the data in; and topoJSON to make the world map. Those scripts are stored in the directory 'external_scripts'. The map was made by Mike Bostock (see Readme), and is stored in 'worldmap-template'. All those scripts are loaded in index.html.

The visualisation is encoded in script.js, which is also loaded in index.html. First, all data is loaded in a queue, and passed on to a callback function containing all the rest of the code. Then, all the loaded data is cleaned from uninteresting data in a second queue, and passed on to a second callback function containing all the now remaing code. (The loading and cleaning could of course be done in one queue.) The data is passed onto functions that are called every time the user makes a change of parameters, or clicks on a country. 

When parameters are changed and no country is selected, the world map is colored according to mondial data with colorMap(). When a country is selected, the world map is colored according to the trade matrix data of that country, with tradColorMap(). 
The selected country, and the words that make up the title are kept in a global variables.

The data is taken from http://faostat3.fao.org/home/E, which is a very (!) complete site by the UN on food data in the world. It is loaded as csv files, which are converted to json files and cleaned from non-usable data using two python files: data_reader.py and matrixData_reader.py. All data related files are stored in 'data_files'.



