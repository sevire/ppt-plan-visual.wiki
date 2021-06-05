# Description and Operation

The application runs as a simple command line app, although this will become more sophisticated in the future.  The app takes a number of parameters which include the plan information which is to be laid out on a slide, and configuration information which drives visual properties such as whether the plotted elements have rounded corners etc.

The output of the app is an updated PowerPoint slide deck with a new slide containing the generated visual.

# Inputs

The inputs to the app are:

- An Excel workbook file path which contains the plan data which drives the layout of the plan on the visual.
- An Excel workbook file path which contains the configuration information which drives styling of the visual.
- The file path of a PowerPoint file which will act as the template for the visual.  The visual will be placed on a new slide within the template.  This allows the user to ensure they are in control of things like the dimensions of each slide.

