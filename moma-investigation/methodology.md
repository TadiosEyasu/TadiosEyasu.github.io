# Methodology

## Data Source(s)

- The data was obtained from the Museum of Modern Art's publicly available collection dataset on GitHub.
- Source: https://github.com/MuseumofModernArt/collection
- Artists.csv contains artist IDs, names, gender, nationality, and biographical information.
- Artworks.csv contains artwork titles, artist IDs, acquisition dates, and other artwork information.
- The datasets were accessed on December 11, 2026.
- Python, pandas, NumPy, and Matplotlib were used in a Jupyter notebook within Visual Studio Code.

## Data Preparation/Cleaning

- Created copies of both original datasets to preserve the raw data.
- Checked both datasets for duplicate rows and checked the Artists dataset for duplicate ConstituentID values. No duplicates were found in these checks.
- Replaced missing values in the Gender column with "Unknown."
- Removed extra spaces and standardized capitalization in gender labels.
- Combined "transgender woman" and "female (transwoman)" with the Female category.
- Preserved the Non-binary category and grouped three remaining gender records under "Other recorded labels."
- Replaced missing or empty values in the Nationality column with "Unknown" and removed extra spaces.
- Converted the DateAcquired column into datetime format. Missing or unparseable dates became NaT.
- Extracted acquisition years and grouped them into decades.
- Separated multiple artist IDs in the Artworks dataset into individual rows.
- Converted ConstituentID values into numeric values before merging the datasets.
- Merged the datasets using ConstituentID to connect artworks with artist gender information.
- Classified unmatched gender information as Unknown for the historical analysis.
- Removed repeated ObjectID and ConstituentID combinations from the historical analysis.
- Limited historical comparisons to complete decades between 1930 and 2019.
- Calculated gender and nationality counts, percentages, and historical trends.
- Exported three final visualizations as PNG files.

## Assumptions

- Each unique ConstituentID represents a distinct artist or creator record.
- Recorded gender and nationality labels are treated as provided by MoMA, except for the documented cleaning and grouping decisions.
- Missing demographic information is treated as Unknown rather than estimated.
- Nationality is used as recorded and does not necessarily indicate birthplace, ethnicity, or current citizenship.
- Acquisition dates represent when artworks entered the collection, rather than when they were created.
- Each artwork-artist pair contributes equally to the historical analysis.
- Percentages provide a more useful comparison between decades than raw acquisition counts because acquisition volumes vary.

## Limitations

- The investigation covers MoMA's collection dataset and does not represent the entire art world.
- The dataset does not necessarily reflect artworks currently displayed in the museum.
- Of the 16,022 artist records, 3,305 were missing gender information.
- A total of 2,481 artist records initially had missing nationality information.
- The merged dataset contained 1,257 records without a matching artist gender record.
- There were 5,463 missing or unparseable acquisition dates, which could not be included in historical comparisons.
- Artists with multiple acquired artworks can contribute multiple times to the historical analysis.
- Grouping certain gender labels simplifies visualization but reduces detail about individual identities.
- Smaller recorded gender categories are included in historical percentage calculations but are not shown as separate lines in the historical visualization.
- The 2020s were excluded because the decade is incomplete.
- The analysis identifies patterns in representation but cannot establish the reasons behind MoMA's acquisition decisions.
