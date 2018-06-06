This is intended to be a living document, to remind me what we should be doing. This is especially important for Summer 2018, when I'll be leaving, and will need to remind myself what happens when I get back.

# Next Few Steps
## Theoretical Galaxy Finding

1. Generate a sample galaxy spectrum, and save it.
2. Generate a grid of spectra: distance, stellar mass, metallicity
3. Convert those grid of spectra into PAU narrow band photometry
4. Create and train a simple classifier.
5. Quantify performance of classifier (completeness, accuracy, contamination, AU/PR curves)

Send to Alexie to send to PAU to request their photometry catalogs

## Finding Galaxies in PAU within COSMOS field
1. Match galaxies between COSMOS and PAU catalog
2. Create a features table and targets table
3. Create and train a predictor.
4. Quantify performance
5. Create a list of dwarf candidates within the full PAU field. (Also add rejected galaxies to catalog)


## Bootstrapping PAU results to HSC
1. Match the full PAU catalog to HSC
2. Using HSC _images_, train a neural network. 
3. Quantify performance. (Cross validate with COSMOS labels?)
