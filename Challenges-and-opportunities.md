* Most of the research projects covered multiple diagnosis areas. There are no specific fields to highlight how much of the funding went towards which area. So, it was difficult to use funding amount in temporal analysis.
Tokenization and Normalization of health care jargon is a big complex. Different set of stopwords had to be created.

* Results of temporal analysis should be overlayed with various diseases that primarily hit during this period. Overlaying this disease information with AOTF research areas could explain if AOTF research projects were reactive or proactive in nature. Also, it will highlight how relevant research areas have been with the conditions/health care issues prevalent during those times.

* Comparing AOTF research areas and funding amounts to other organizational funded research areas will explain if there is funding overload in some areas, or lack of funding. Such analysis will also highlight if the research areas are complementary or supplementary in nature with the industry.

* The word cloud allowed to show all 470 keywords and frequency of words was being displayed through font size. However, it was challenging to show all those keywords in any other layouts.  As a trade off- for the network analysis, I picked only keywords which showed up in the text at least 6 times for the Kambada Kawai layout.

* I found a lot of spelling mistakes and related issues in data due to which Word Co-occurrence algorithm was not producing correct results and had to manually review all keywords. Use of existing stop words list along with standard tokenization technique with this healthcare dataset was a challenge so edited the network file multiple times

* Not having an Undo capability in GUESS made things much more time consuming too, one single mistake made me redo all again.  As a consolation, it was kind of a blessing in disguise in that I discovered a lot of its features. Down the road I see a need for industry specific stop words list and tokenization technique, GUESS tool improvement.

* Since the geospatial map shows the potential collaboration links among the institutions, it would be helpful to show the network connections based on the keywords. However, trying to create the networks where there are three keyword columns with multiple rows per institution poses some complexities. In addition, the need to use other software like Photoshop, Adobe Illustrator and/or GIMP to overlay the network onto the map also adds to the complexity and is time consuming. The network overlay will certainly be an informational piece to add on the geospatial map for future visualization.

* Due to creation of five time slices per network the main challenge was a presentation of significant part of the details without compromising the clarity of the images. Since number of the nodes (number of PIs and diagnoses) increased proportionally with every cumulative time slice,  in order to minimize crowding of the nodes  the last two slices for PI-Diagnosis were restricted to edges with weight >1. Respective isolated nodes were subsequently removed. In addition, we encountered that Gephi cannot provide persistent coloring of the Blondel communities by modifying the color based on the percentage of the specific community size in relation to the other communities per time slice. We will continue investigating possibility to use specific colors per community to ensure their color consistency.

* Furthermore, we will work on identifying links between diagnoses and ICF items and will add respective time slices to the previously created network maps.

* In Tableau it took quite a while to get the layout of the dashboard in a way I felt was easy to use, and made the most efficient use of screen space.  This took several hours.  Now that I am more fluent in Tableau, I can more quickly add additional options, and will likely do this before submitting the final version.   
Longer term, it would be useful to connect the Tableau template directly to the AOTA database, so that it can be used on an ongoing basis to easily examine submitted research data.

* A general overall challenge was coordinating data and visual presentation across the team members.  For instance, our Temporal analysis uses time slices by decade, and the network visualizations use 7 year time slices.  We didn’t realize this issue until it was too late to fix for this submission. This is something we will try to harmonize better for the final presentation.  We were able to coordinate a common PowerPoint template and color scheme so the final product presentation looks professional and make it easy to understand key insights from our work.

