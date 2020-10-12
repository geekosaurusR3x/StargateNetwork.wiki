# Draft

## TODO : need better explaination

The idea is simply to convert the 9 symboles sequence into something we can contact over internet

## Conversion

| A   | B   | C   | E   | F   | G   | H   | I   |
| --- | --- | --- | --- | --- | --- | --- | --- |

## Explaination

- A -> space ship or planet number (will be alway 0 for now)
- B -> continent (will always be between 0 and 4)
- [C,H] -> Ip from internet converted to base 38
- I is last symbol the origin (or for now the 39 "the earth symbol")

The idea is :

Converting ip list symbols into int
Converting intip to base 38 (only 38 symbole) -> list of seven symbols
remove first symbol and just using this list of 6 symbols

Convertir 6 symbols string into int
if int inferior at max int ([38,38,38,38,38,38]) adding 1 to the list at beginning
else add 0
Converting stargate list symbols into int
Converting intstargate into base 256 -> list of 4 symbols