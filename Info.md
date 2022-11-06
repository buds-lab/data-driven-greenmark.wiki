The `GM_buildings_raw_3583.csv` dataset consists of 3583 entries and is obtained from BCA's Super Low Energy Building (SLEB) [website](https://www.sleb.sg/Building/GreenMarkBuildingsDirectory). Of these, 137 entries do not have a building type given from the website.

Note that the raw file has 3584 entries but there was an issue loading one of the entry, hence, there is a total of 3583 entries. 

There are 23 building types stated on the website. Buildings with building type 'Residential' and 'Public Housing' are filtered out. There are also no buildings with type 'Rapid Transit System' from the website. The remaining 20 building types are consolidated into 6 main types for simplicity:

| Consolidated building type | Building type given from website |
| -------------------------- | -------------------------------- |
| Commercial                 | Commercial, Healthier Workplaces, Office, Office Interior |
| Hotel                      | Hotel |
| Industrial                 | Data Centre, Industrial |
| Institutional              | Institutional, Institutional (Healthcare), Institutional (School), Laboratories  |
| Others                     | District, Infrastructure, Mixed Development, Others, Park |
| Retail                     | Restaurant, Retail, Retail (Tenant), Supermarkets |

The grouping of building types is done in `add_cols_3583.ipynb`.

**Code for scraping and formatting the dataset** (data-driven-greenmark/Code for scraping and formatting data/):
1. `scrape_directory.py`
    - To scrape the URL of all buildings from the SLEB website (3583 entries)

2. `sleb_urls.py`
    - Store the URLs from `scrape_directory.py`

3. `scrape_url.py`
    - To scrape the details of each building from each URL and create a csv file for the dataset
    - Resulting dataset: `GM_buildings_raw_3583.csv` (This is the new dataset)

4. `format_df.ipynb`
    - To format the dataset according to `bca_greenmark_bdgs_cleaned.csv`: 
        - Split the column `ESD/ESCO/Green Consultant` into 3 columns
        - Renamed columns according to `bca_greenmark_bdgs_cleaned.csv`
        - Reordered columns according to `bca_greenmark_bdgs_cleaned.csv`
    - Resulting dataset: `GM_buildings_formatted_3583.csv` (This is the new dataset based on the formatting from the old dataset)

5. `scrape_by_type.py`
    - To scrape and retrieve the building type of each building in the SLEB website.
    - Creates a csv file for each building type.

6. `merge_all_types.py`
    - To merge all the files of the building types (as indicated in the table above)
    - Resulting dataset: `GM_new_types_3583.csv` - 3583 entries including 137 entries without a given building type

**Pre-processing** (data-driven-greenmark/Pre-processing/):
1. `add_cols_3583.ipynb` - For `GM_new_types_3583.csv` to format buildings from the new website only:
    - Adds columns for storeys and category of green features
    - Groups building types into the 6 main types
    - Removes the following buildings:
        * Without GM award data: 2
        * Buildings of type `Residential`: 410
        * Buildings of type `Public Housing`: 73
        * Without info on green features: 1385
        * Without given building type: 137

**The final resulting dataset `GM_given_types_cleaned_3583.csv` has 3593 - 2 - 410 - 73 - 1385 - 137 = 1586 entries. This data is used for the plots.**

**Datasets** (data-driven-greenmark/Datasets/):
1. `GM_buildings_raw_3584.csv` - dataset from website with little formatting (3584 entries)
2. `GM_buildings_formatted_3583.csv` - dataset from website after renaming, cleaning and formatting done in `format_df.ipynb` (3583 entries).
3. `GM_new_types_3583.csv` - Dataset after including columns for building types (3583 entries), done in `merge_all_types.py`.
4. `GM_given_types_cleaned_3583.csv` - Dataset after further formatting done in `add_cols_3583.ipynb`. **This will be used for the plots**. 

**How the data is scraped and formatted from the SLEB website:**
1. Run `scrape_directory.py` to obtain the URLS of each building using the Selenium library (Time taken: approximately 5 hours)
2. Save the URLs in `sleb_urls.py`
3. Run `scrape_url.py` to access every URL retrieved and scrape the required data. This data is compiled in`GM_buildings_raw_3584.csv` (Time taken: approximately 3 hours)
4. Run all cells in `format_df.ipynb` to properly format the raw data. This data is compiled in`GM_buildings_formatted_3583.csv`
5. Run `scrape_by_type.py` to retrieve the building types of each building from the SLEB website. (Time taken: approximately 3 hours)
6. Run `merge_all_types.py`to merge all the buildings of different types into one file and add the building type column. This will create `GM_new_types_3583.csv`.

**Notebooks plots, frequency analysis and comparison tool** (data-driven-greenmark/Plots notebook/):
1. `plots_website_given_types_3583.ipynb` - Plots involving only buildings with a given type in `GM_given_types_cleaned_3583.csv`, except for the plot on "Number of Buildings By Rating over time", which includes all 3583 buildings.

### Info on Plots

**Recertified buildings and building scores**

For recertified buildings, the last two awards are taken and each award are given a score as follows:

| Green Mark Award Name                    | Score |
| ---------------------------------------- | ----- |
| Green Mark Certified                     | 4     |
| Green Mark Gold                          | 3     |
| Green Mark Gold (Positive Energy)        | 3     |
| Green Mark Gold Plus                     | 2     |
| Green Mark Gold Plus (Zero Energy)       | 2     |
| Green Mark Gold Plus (Super Low Energy)  | 2     |
| Green Mark Platinum                      | 1     |
| Green Mark Platinum (Zero Energy)        | 1     |
| Green Mark Platinum (Positive Energy)    | 1     |
| Green Mark Platinum (Super Low Energy)   | 1     |

The recertification score is obtained by subtracting the last two award scores i.e.:

Recertification score = (Score of second most recent award) - (Score of most recent award)

The recertification score determines the change in rating for that building. A positive recertification score means that the building has gotten a better Green Mark rating in its most recent recertification. A negative recertification means that the building has gotten a lower Green Mark rating in its most recent recertification. The magnitude determines how much of an improvement/drop was obtained in the building's Green Mark rating in its most recent recertification.