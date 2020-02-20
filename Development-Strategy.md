# Overview

Since the new Nephrotoxicity graphics will be deployed in our safetyGraphics shiny app, they will be built using some combination of R and javascript/html. This document lays out a few possible approaches

1. **htmlwidget** - Basically follow the model for hep-explorer.  
2. **htmlwidget + Stats** - Build in statistical modeling with R via an API.  
3. **htmlwidget + Stats + Static graphics** - create static graphics (suitable for reporting) in parallel with widget
4. **Shiny modules** - Develop interactive graphics (and all associated bells and whistles) in R using shiny modules!