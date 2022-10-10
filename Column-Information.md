**Information on each Column in the Dataset:**

| No | Column Name           | Info |
| -- | -------------------   | ---- |
| 1  | bca_id                | BCA ID given from the website. IDs from the old website are numbers while IDs from the new website is an alphanumeric string. |
| 2  | building              | Name of the building/project. |
| 3  | award                 | Green Mark award rating given to the building. |
| 4  | fy                    | Year the Green Mark award was given. |
| 5  | gfa                   | Gross floor area (GFA) of the building. |
| 6  | address               | Address of the building. |
| 7  | postal_code           | Postal code of the building. |
| 8  | district              | District code where the building is located. |
| 9  | developer             | Developer for the building. |
| 10 | architect             | Architect for the building. |
| 11 | structural_eng        | Structural engineer for the building. |
| 12 | me_eng                | Mechanical & electrical engineer for the building. |
| 13 | land_cons             | Land consultant for the building. |
| 14 | qs                    | Quantity surveyor for the building. |
| 15 | main_contractor       | Main contractor for the building. |
| 16 | fac_mgt               | Facilities manager for the building. |
| 17 | esd_cons              | Environmental sustainability design (ESD) consultant for the building. |
| 18 | esco_cons             | Energy Services Company (ESCO) for the building. |
| 19 | green_cons            | Green consultant for the building. |
| 20 | description           | Description of the building. |
| 21 | acoustic_cons         | Acoustic consultant for the building. |
| 22 | facade_cons           | Facade consultant for the building. |
| 23 | light_cons            | Light consultant for the building. |
| 24 | green_features        | Green features found in the building. |
| 25 | building_use          | Type of building given from the SLEB website. |
| 26 | storeys               | Storeys for the building. This info is added in `add_cols.ipynb`. |
| 27 | building_use_manual   | Type of building using code from `add_cols.ipynb`. |
| 28 | main_category         | Green feature categories which the building's green features belong to.|
| 29 | main_category_grouped | Building's green feature categories but with duplicate categories removed. |