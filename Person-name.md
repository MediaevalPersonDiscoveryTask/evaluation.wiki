Field `personName` is common to several file format (either reference or submission files).
It must only contain lower case latin alphabet characters (`a` to `z`) with diacritical.
Hyphens and white spaces must be replaced by `_` (underscore). 

Since queries will be made using the `firstname_lastname` convention, person names should include both the first name and the last name, in that order, whenever possible. 
You may use aliases if the person is only introduced by their alias (e.g. `madonna` for Madonna Louise Ciccone)

#### Example of valid person names

- `johann_poignant` for Johann Poignant
- `herve_bredin` for Herv**é** Bredin
- `marie_antoinette_josephe_jeanne_de_habsbourg_lorraine` for Marie**-**Antoinette Jos**è**phe Jeanne de Habsbourg**-**Lorraine
- `sarkozy_nicolas` is also valid but could be improved by switching to `nicolas_sarkozy`

#### Example of invalid person names

- `Herve_Bredin` (lower case only)
- `claude barras` (no space)
- `françois_hollande` (no diacritical)
- `obama_barack` (first name should come first)