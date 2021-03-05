# January 22, 2021

Time predicted: 1 hour

Time taken: 1 hour

## R Basics
### Basics of R Syntax
*  & (means AND)
*  | (means OR, not bitwise operator suprisingly)
### R scalars and vectors
* "scalars are single numbers, the "atomic" parts of more complex datatypes"
* supported scalar types are
1. boolean constants: TRUE and FALSE (logical)
2. integers, floats and complex numbers (numeric)
3. strings (charracter) Strings. These have the mode character.
* extras are list, function, expression which can combine
* str() compactly display the internal structure of an R object
* integer and numeric assignments...

`a <- 7`

`b <- 6:7 ` 

`a` will be a numeric, but `b` will be an integer, if you want to explicitly assign `a` as an integer do:

`a <- 7L`

... this means that

`a == b[2]` is `TRUE` but
`identical(b[2], a)` is  `FALSE`

* all elements of vectors must be of the same type (if you do):

`mixedType <- c(1, 2.0, "3", TRUE)`

... you will get characters for each element, the types are coerced to character silently

*  `seq(from=2, to=6, by=2)` is the same as `seq(2,6,2)` which makes `2 4 6`

* if you add to an index beyond what you have, it's allowed... R will fill the intermediary spots with NA
`x[7] <- 7` returns  `1  2  3  4 NA NA  7`

* `cbind()` column binds (vertical attach), `rbind()` row binds (horizontal attach)

### Dataframes
* stringsAsFactors = FALSE ensures R WONT convert all strings in the input to factors (to be avoided)

## Subsetting
* `plasmidData[c(1, 2), ]` extracts rows 1 and then 2, `plasmidData[c(3, 1), ]` extracts row 3 and then 1, `plasmidData[c(1, 2, 1, 2, 1, 2), ]` extracts row 1, then 2, then 1 again labelled 1.1 and 2 again labelled 2.1, 1.1, 2.2
* works the same for columns
* `plasmidData$Name[plasmidData$Ori != "ColE1"]` is for filtering
* `order(plasmidData$Size)` for sorting
* "grep() matches substrings in strings and returns a vector of indices"

## Control structures of R
* ! - not equals
* == - equals
* < - less than
* \> - greater than
* <= - less than or equal
* \>= - greater than or equal
* all - are all values in the set TRUE
* any - are any of the values in the set TRUE
* exists - does the object exist
* is.character - is the object of type character
* is.factor - is the object of type factor
* is.integer - is the object of type integer
* is.null - is the object null
* is.na - is the object NA
* is.nan - is the object infinite.
* is.numeric - is the object of type numeric
* is.unsorted - is the object sorted
* is.vector - is the object of type vector

### References
Steipe, B., & Isserlin, R. (2020, December 30). BCB420 - Computational System Biology R - Basics. Retrieved January 22, 2021, from https://bcb420-2021.github.io/R_basics/
