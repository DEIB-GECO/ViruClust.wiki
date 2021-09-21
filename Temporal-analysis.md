The Temporal Analysis allows to optionally choose a specific lineage (else, all lineages are included); a location of interest must be selected using the continent/country/region/sub-region levels.

<p align="center">
<img src="images/mode2-1.png" width="700">
</p>

Two working modes are available:
<ul>
<li>Two-period comparison (two arbitrary periods, i.e., target and background)</li>
<li>N-period alaysis (weekly/monthly periods within a given time interval)</li>
</ul>


***


### Two-period comparison

We count sequences by collection date over time, selecting two arbitrary periods, respectively referenced as <i>target</i> and <i>background</i>.
The analysis produces a protein-specific target/background comparison of the prevalence of amino acid changes.

<p align="center">
<img src="images/mode2-2.png" width="700">
</p>

Considered amino-acid changes can be filtered according to percent in the background and target, and according to p-values and odd ratios. 
Users can choose which proteins to see in the results and which particular changes to be highlighted (e.g., from ECDC annotations or prevalent changes that are present in >75% of the lineage sequences).

<p align="center">
<img src="images/mode2-3.png" width="700">
</p>


Filtered amino acids changes are then presented within a table, which provides, for each amino acid change, comparative analysis of target vs background, with p-values, odd ratios prevalence in the target and in the background. Columns can be reordered and important/characteristic changes of the lineages can be highlighted.

<p align="center">
<img src="images/mode2-4.png" width="700">
</p>

Amino acid changes of each target period can be then visually and comparatively inspected as bar charts on given proteins, where absolute counts are shown, and p-values and odds ratios can be inspected; several protein domains can also be visualized.

<p align="center">
<img src="images/mode2-5.png" width="700">
</p>

***


### N-period analysis

We count sequences by collection date over time, selecting weekly/monthly periods within a given time interval. 
The analysis produces a protein-specific target/background comparison of the prevalence of amino acid changes.

<p align="center">
<img src="images/mode2-6.png" width="700">
</p>

When several period (weeks or months) are compared, each period is considered as a target with the precedent period as a background, so as to show trends in relative prevalence.  

<p align="center">
<img src="images/mode2-7.png" width="700">
</p>

Considered amino-acid changes can be filtered according to percent in the background and target, and according to p-values and odd ratios. Filtered amino-acids are then presented within tables (similar to the previous mode) associated to each target/background pair and as a single heat map (shown below) comparing all target/background pairs

<p align="center">
<img src="images/mode2-8.png" width="700">
</p>

Amino acid changes of each target period can be then visually and comparatively inspected as bar-charts on given proteins as in the previous mode.




