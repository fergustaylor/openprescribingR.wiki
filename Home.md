Welcome to the openprescribingR wiki!

Using the (beta) RESTful API and a few lines of R, I've made a small set of functions to download and import OpenPrescribing data directly into RStudio.
You could still download it onto your desktop directly from the API, but I think that doing this in-studio makes it much more reproducible.

20/08/17: I'm currently working on a script to inspect the data imported from openprescribing.net against the official publications at NHS digital for validation in research, but this will be take some time to run, require a lot of data storage (depending on what it's checking) and I've no reason to doubt the data at OpenPrescribing.net.

# Spending
Retrieve total spending and items by CCG or practice on a particular chemical, presentation or BNF section. (Spending is calculated using the actual_cost field in the HSCIC data, items using the total_items field.)

## 1. Spending by code
Queries from August 2010 to date and returns total spending and items by month

| Output                    | Function      |
| --------------------------|:-------------:|
| Total prescribing spending by month | spending_by_code() |
| Total by BNF code by month | spending_by_code(BNF_code = "0212")|
| Total by BNF section by month | spending_by_code(BNF_code = "2.4")|
| Reference with other openprescribingR funct | spending_by_code(BNF_code = drug_details(BNF_section = "2.4")$id[1])|
| Or.. | id <- drug_details(BNF_section = "2.4") %>% dplyr::filter(name=="Beta-Adrenoceptor Blocking Drugs") %>% dplyr::select(id)
|  |  spending_by_code(BNF_code = id) |

## 2. Spending by CCG
Queries from April 2013 to date and returns spending and items by CCG by month.

| Output                    | Function      |
| --------------------------|:-------------:|
| Spending by CCG on a chemical | spending_by_CCG(chemical_code = "0212000AA")|
| Individual CCGs by code |spending_by_CCG(CCG_code = "03V")|
| Individual CCGs by code on a chemical |spending_by_CCG(CCG_code = "03V", chemical_code = "0212000AA")|

## 3. Spending by practice
Queries from August 2010 to date and returns total spending and items by practice by month.
You must specify either an organisation, or a date.

| Output                    | Function      |
| --------------------------|:-------------:|
| Spending by all practices on a BNF section | spending_by_practice(BNF_section_code = "0212")|
| Spending by all practices on a chemical |spending_by_practice(chemical_code = "0212000AA")
| Spending by all practices on a presentation | spending_by_practice(presentation_code = "0212000AAAAAAAA")|
| Spending by an individual practice | spending_by_practice(practice_code = "H81068")|
| Spending by all practices in a CCG | spending_by_practice(CCG_code = "03V")|
| Spending by all practices on a bnf section, April 2015 | spending_by_practice(BNF_section_code = "0212", date_code = "2015-04-01")|

Or a variation of the above (with at least 1 practice_code, date_code, or CCG_code).
N.B A BNF section gives a prefix to the chemical, which gives a prefix to the presentation/product format. 
e.g. "0212" are lipid-regulating drugs, "0212000AA" is Rosuvastatin Calcium, "0212000AAAAAAAA" is Rosuvastatin Calc_Tab 10mg.

# Information
Methods to retrieve information about CCGs, practices, and BNF codes.

## 4. Drug Details
Search for the official name and code of BNF sections, chemicals and presentations.

| Output                    | Function      |
| --------------------------|:-------------:|
| All BNF sections, chemicals and presentations matching a name (case-insensitive) | drug_details(name= "lipid")|
| All chemicals and presentations matching a code |drug_details(chemical_or_presentation_code= "0212000AA")|
| All BNF sections matching a code | drug_details(BNF_section_code= "2.4")|
| All BNF sections, chemicals and presentations exactly matching a name or code | drug_details(exact_name_or_code= "212000AA")|

Or a variation of the above (with at least 1 name, chemical_or_presentation_code, BNF_section_code, or exact_name_or_code).
N.B For now the use of multiple terms in one category requires "&q=", e.g 
drug_details(name="lipid&q=drug")

## 5. Organisation Codes
Search for details about a CCG or practice by code or name.

| Output                    | Function      |
| --------------------------|:-------------:|
| All organisations matching a code or name | organisation_codes(organisation_code_or_name= "wish")   |
| All CCGs matching a code or name |organisation_codes(CCG_code_or_name= "Gloucester")|
| All practices matching a code or name | organisation_codes(practice_code_or_name= "Gloucester")|
| All organisations exactly matching a code or name | organisation_codes(exact_name_or_code= "99H")|
| Multiple search terms | organisation_codes(organisation_code_or_name= "Beaumont&q=Gloucester")|

Or a variation of the above (with at least 1 organisation_code_or_name, CCG_code_or_name, practice_code_or_name, or exact_name_or_code).
N.B For now the use of multiple terms in one category requires "&q=", e.g 
organisation_codes(organisation_code_or_name= "Beaumont&q=Gloucester")

## 6. List size and ASTRO_PUs by CCG or practice
Search for details about a CCG or practice by code or name. Returns values for all months available.

| Output                    | Function      |
| --------------------------|:-------------:|
| Total list size for all CCGs | list_size()   |
| Total list size for all practices by practice code, or CCG code | list_size(list_size_by_code= "03V")|
| ASTRO-PU cost and items for practices by practice code, or CCG code | list_size(ASTRO_PU_by_code= "03V")|

## 7. CCG boundaries
Search for the boundaries of a CCG, or location of a practice, by code. Returns GeoJSON as default.
Or as a Simple Features Collection if `as_sf = TRUE`.

| Output                    | Function      |
| --------------------------|:-------------:|
| Boundaries of all CCGs | CCG_boundaries_or_location()|
| Boundaries of an individual CCG | CCG_boundaries_or_location(CCG_code = "99H")|
| Location (approximate) of a practice in a CCG | CCG_boundaries_or_location(CCG_code = "99H", practice_code = "P87003")|
| Location (approximate) of a practice | CCG_boundaries_or_location(practice_code = "P87003")|
|  |  | 
| Return as sfc. | CCG_boundaries_or_location(as_sf = TRUE)| 
|  | CCG_boundaries_or_location(CCG_code = "99H", as_sf = TRUE)| 
|  | CCG_boundaries_or_location(CCG_code = "99H", practice_code = "P87003", as_sf = TRUE)| 
|  | CCG_boundaries_or_location(practice_code = "P87003", as_sf = TRUE)| 
|  |  | 
| Location (approximate) of all practices in a CCG | location_function(CCG_code, as_sf = TRUE/FALSE)| 
| Location (approximate) of all practices in a CCG | location_function("99H", as_sf = TRUE)| 


