A background survey of related work and a full list of references.

## Background Survey

There are a lot of existing projects for visualizing dependencies (e.g. package dependencies within the same package). There are also existing projects for visualizing open source communities, developer interaction, and the evolution of code within a single repository over time. So far, there does not seem to be any projects for visualizing "plagiarism", copy-pasting, or which pieces of code snippets learn from who. 

The nature of our data is such that it contains nodes (code snippets) that directionally relate to each other. In this sense, it is a bit like a directed graph. There are multiple visualizations of directed graphs, but we would like to emphasize the percentage content of copying between code snippets. 


## Code Samples
* Cluster Dendrogram: http://bl.ocks.org/mbostock/4063570
* Collapsible Tree: http://mbostock.github.io/d3/talk/20111018/tree.html
* Draggable Tree: http://charts.animateddata.co.uk/datavistree/
* Weighted Tree: http://vizuly.io/product/weighted-tree/?demo=d3js
* Sankey: http://sankey.csaladen.es/
* Dependency Tree: http://bl.ocks.org/shunpochang/66620bad0e6b201f261c
* Hierarchy Tree: http://www.whodotheyserve.com/#map/gylNwpQO-l/node/x1oPWD2tJg

## References
Alexandru Telea and David Auber. 2008. Code flows: visualizing structural evolution of source code. In Proceedings of the 10th Joint Eurographics / IEEE - VGTC conference on Visualization (EuroVis'08), Anna Vilanova, Alex Telea, Gerik Scheuermann, and Torsten Möller (Eds.). The Eurographs Association & John Wiley & Sons, Ltd., Chichester, UK, 831-838. DOI=http://dx.doi.org/10.1111/j.1467-8659.2008.01214.x

Michael Ogawa and Kwan-Liu Ma. 2010. Software evolution storylines. In Proceedings of the 5th international symposium on Software visualization (SOFTVIS '10). ACM, New York, NY, USA, 35-42. DOI=http://dx.doi.org/10.1145/1879211.1879219

## Papers to look at
http://www.cs.rug.nl/~alext/PAPERS/VISSOFT13/paper.pdf
http://vis.cs.ucdavis.edu/papers/softvis2010.pdf