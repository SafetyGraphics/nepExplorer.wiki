# Overview

Since the new Nephrotoxicity graphics will be deployed in our safetyGraphics shiny app, they will be built using some combination of R and javascript/html. The biggest decision is whether to design this graphic as a standalone Shiny Module or as an htmlwidget. A brief discussion of each approach is provided below. 

# htmlwidget

The main advantages of htmlwidgets include:
- established workflow exists - all existing graphics are created using this process
- interactive graphics are modular - can be used in other web frameworks
- interactive graphics are exportable - a graphic (and all of it's interactive controls) can be exported to a standalone html file
- fully customizable interactivity - can add almost any custom interactive behavior

The drawbacks include: 
- lots of javascript involved - Core of the package written in javascript. Not easy for R programmers to adjust. 
- limited built-in statistics capabilities - need to link to R to add stats (this is somewhat complex)
- limited data handling capabilities - complex data manipulation may be slow (especially in large data sets). It's possible, but complex, to run data manipulation in R. 

While much of the coding is done in javascript, there are some R tasks that would be needed: 

1. Create static snapshots of summary chart - used for reporting/validation
2. Create static snapshots of details charts - used for reporting/validation
3. Add statistical inference in R 
4. R-based data mapping function before data is loaded in to js graphic

# Shiny Modules
Shiny modules has roughly the opposite profile. The advantages include: 
- minimal javascript involved - Core of the package written in R. Easier for R programmers to contribute. 
- robust built-in statistics capabilities - easy to incorporate statistical testing
- robust data handling capabilities - standard workflow available for complex data manipulation (especially in large data sets). 

Drawbacks are: 
- no established workflow exists - no existing graphics are created using this process
- interactive graphics are not modular - can't be used in other web frameworks
- interactive graphics are not exportable - while a snapshot of a graphic can be exported, it is not at all trivial to include interactive controls
- fully customizable interactivity - significant interactivity is available in R, but highly custom workflows may be difficult or impossible to implement without javascript