# Overview

Since the new Nephrotoxicity graphics will be deployed in our safetyGraphics shiny app, they will be built using some combination of R and javascript/html. This document lays out a few possible approaches

1. **htmlwidget** - Basically follow the model for hep-explorer.  
2. **htmlwidget + Stats** - Build in statistical modeling with R via an API.  
3. **htmlwidget + Stats + Static graphics** - create static graphics (suitable for reporting) in parallel with widget
4. **Shiny modules** - Develop interactive graphics (and all associated bells and whistles) in R using shiny modules!

# R Tasks 

1. Create interactive plotly versions of charts - used for data exploration, etc. 
2. Create static version of summary chart - used for reporting/validation
3. Create static version of participant details charts - used for reporting/validation
4. Create control framework in shiny
5. Add statistical inference in R
6. R-based data mapping function before data is loaded in to js graphic


# Technical concerns
- Can't easily export complex (linked charts, complex controls, etc)  R-based interactive graphics to a standalone report