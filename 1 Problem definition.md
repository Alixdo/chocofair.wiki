# Chocofair visualisation
A visualisation of import and export of cocoa beans and chocolate bars worldwide
by Alix Dodu
## Problem Description  
Most cocoa famers and their families have to survive on less than 1 euro per person per day. This leads to substandard living condition, child labor and, as shown in video, most of them probably have never seen a chocolate bar in their life, let alone bought it. Fairtrade programs try to ameliorate the economic situation of cocoa farmers by offering a fairer price for cocoa. This, however, often leads to a rise of chocolate bars price. Since chocolate buyers in the West and elsewhere often don't know where the cocoa they are buying comes from, they are not inclined to pay more. Since the production of chocolate bars is a complicated process, involving different core products like cocoa butter, cocoa powder and sugar, it is difficult to show the impact of all its production steps and trades on the final price. In this visualisation, the import and export of the core raw material and product are visualised: cocoa beans and chocolate bars. 
## Visualisation and data 
The different parts of the visualisation are described below, as well as the data used in every one of them. First, the primary part of the visualisation is described, which will be finished at the end of this project in any case. It consists of an interactive world map, with two checkboxes on the side (see sketch below). The checkboxes permit to navigate between the visualisation of im-/export of **cocoa beans** and **chocolate products**. When the user has chosen a commodity, he or she can click on a country to see its im- and export relations with other countries. Those are represented by a yellow arow with a 3D effect: it seems to come out 
of the selected country and falls back in a bow to related countries. The arrows points form exporting countries to importing countries. If this arrow visual proves to be too complicated to implement, the arrow can be replaced by a color: red if the selected country is importing to the related country, and blue if the selected country is exporting from the related country.  
The data used in this first part, like most data that will be used in the visualisation, comes from the FAOSTAT webpage: http://faostat3.fao.org/. They have an incredible amount of data pertaining among other things to worldwide food production and trade. This includes the import and export quantity from and to most countries in the world of cocoa beans and chocolate products. According to their own description, these products "include sweetened cocoa powder, chocolate and other food preparations containing cocoa, as well as sugar confectionery containing cocoa in any amount." 

When the first part is done, the second element to be added is a pop-up description of the price of a chocolate bar and/or the wage of cocoa farm labourers in the selected country. This pop-up will probably sit next to the world map. The price of a chocolate bar in every country worldwide is not easy data to find, but FAOSTAT provides anual consumer prices of chocolate productes in USD/Tonne for every country worldwide, which is a also a good measure of chocolate prices. Cocoa farmer wages can also be found on the FAOSTAT website, in the form of annual producer price: USD/Tonne cocoa beans received by the farmer.  
A nice add-on to the second part would be to also display the prices of fairtrade chocolate bars and the price received for fair trade cocoa beans. However, those numbers are hard to asses.

Finally, the countries can be colored according to how much they import(blue) and/or export(red). This would be done using two color scales: dark red-light red and dark blue-light blue. The scales would have five steps, dividing the data along the median and quartiles. Countries which both import and export would be hatched in two colors. The data is the same as in the first part, and is given in Tonne per year. However, in the visualisation Tonne per capita per year will be displayed, so the numbers have to be divided by the population for every country. 

If by some mircale there is still time, a timeline can be added at the bottom of the visualisation, to scroll between the years 2000 to 2011.
 
![Sketch of the visualisation.](https://github.com/Alixdo/chocofair/blob/master/Sketch1.png)

## Separate parts of the programming
main.html contains the skeleton of the website, style.css the formating. The amount of data is very big, and are thus saved in the main directory as different csv files. They are imported into scrit.js, in which the world map is build using d3 and one of its modules: d3 geo. d3 geo requires a topo json format map. An option for the world map to be used is http://techslides.com/demos/d3/d3-worldmap-boilerplate.html. Most country names on the map match with the data country names, however not all, and some adjustements will have to be done by hand. Moreover, unnecessary data needs to be filtered out using python.

## Potential Problems
Two big potential problems come to mind: the first one is that the data is not available for all countries. If a small number of countries don't have data on im- and export, this could be overlooked. If, however, many countries did not give their im- and export numbers of chocolate products and cocoa beans, the solution would be to look elsewhere for the data.

The second big problem will probably have something to do with zooming in and out of the map. The arrows have to stay proportional and on the right countries. This can be achieved by reading documentation and looking for examples where arrows between countries have already been visualised. 

## Similar visualisations
A very similar concept, altough this one is in 3D and pertains to military trade, is http://nisatapps.prio.org/armsglobe/. Unluckily, the code is probably too complex to really be of any help. However, the idea of beeing able to select all commodities and represent them with a different shade is a good idea.. 

Many inspirational examples for the visualisations of the arrows can be found at http://www.vox.com/2014/8/26/6063749/38-maps-that-explain-the-global-economy/. See for instance the images below. 

![] (http://cdn0.vox-cdn.com/uploads/chorus_asset/file/664080/oil_map.0.png)
![] (http://cdn3.vox-cdn.com/uploads/chorus_asset/file/663148/Screen_Shot_2014-08-19_at_10.58.57_AM.0.png)





