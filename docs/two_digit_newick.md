# Project TwoDigitNewick

## Introduction

[Project TwoDigitNewick](two_digit_newick.md) is the successor of [The Rampal
Etienne Project](rampal_etienne.md), with the goal of improving run-time speed.

[Project TwoDigitNewick](two_digit_newick.md) has been developed by (sorted
alphabetically on first name):

- [Rampal Etienne](http://www.rug.nl/biologie/onderzoek/onderzoekgroepen/cocon/people/etienne/index): researcher
- [Richel Bilderbeek](http://www.richelbilderbeek.nl/): programming

[Project TwoDigitNewick](two_digit_newick.md) started in May 2010.

## Table of contents

- Procedure
- Same results
- Speed comparison

## Procedure

The code of [The Rampal Etienne Project](rampal_etienne.md) is compared to the
new code in result and speed.

All measurements have been performed on the same computer. In all simulations,
the value of parameter theta was set to 10.0.

## Same results

In a previous project, 162 different phylogenies, with complexities from 24 to
866052, were used to compare ProjectRampal_EndVersion2 to someone else's
simulation, and it was concluded that these simulations calculate identical
probabilities for identical phylogenies and theta's.

These same phylogenies are used to test that ToolTwoDigitNewick (this project)
calculates the same probabilities as ProjectRampal_EndVersion2.

- [View these results as a web page (htm)](two_digit_newick_results_compare.md)
- View these results (xls)
- [View these results (ods)](files/ProjectTwoDigitNewickResultsCompare.ods)

## Speed comparison

The goal of [Project TwoDigitNewick](two_digit_newick.md) is to be able to
determine a phylogeny's complexity faster for more biological phylogenies.

Dr. Etienne delivered a phylogeny measured in the field. Because the phylogeny's
complexity was about 4.8 x 10^87, it was simplified to a range of complexities
both simulations can handle. These simplifications were performed by the
[tool](https://www.richelbilderbeek.nl/Tools.htm) SimplifyNewick.

- [View these results as a web page (htm)](two_digit_newick_speed_compare.md)
- View these results (xls)
- [View these results (ods)](files/ProjectTwoDigitNewickSpeedCompare.ods)
