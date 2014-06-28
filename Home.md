## Introduction
[otu.lear](http://github.com/nattomi/otulear) is a module of the more complex [otu.lea](http://workforce.zmml.uni-bremen.de/) project. It is used for generating plain text and pdf reports about the performance of the users of the main [otulea](http://www.ifeb.uni-bremen.de/otulea/reaApplication.html) test-taking application. Report generation is currently done by the R/PHP scripts located in [nattomi/otulear/scripts](http://github.com/nattomi/otulear/tree/master/scripts). However, as otu.lear originally started as an R package, another [folder](http://github.com/nattomi/otulear/tree/master/otulea) exists -- although at the moment it's not developed further, we decided to keep it in master for a while.

## Report generation
Report generation is a process consisting of the following steps:
a) Load content of input data sources (such as .xml files) into memory
b) Extract information to be reported
c) Organize information to be reported into a structured form (such as .xml or .tex files)
d) If needed, run external program (such as pdflatex) to process the output of c)