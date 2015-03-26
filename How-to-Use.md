# Welcome to the Babelish wiki!

## A very simple use case:

On the test data folder there are some examples like: https://github.com/netbe/Babelish/blob/master/test/data/test_data_multiple_langs.csv

And to generate a .strings file, the command would be:
`babelish csv2strings --filename test_data_multiple_langs.csv --langs English:en,German:de, French:fr,Spanish:es`


***

## Tip: use configuration files!

@netbe: _"I usually don't use the command arguments but use a config file on project"._ Take a look in this section (example file: https://github.com/netbe/Babelish/blob/master/.babelish.sample)


***

## Escape a row in the .csv file:

You can escape rows using the configuration:

1. In the row you want to escape you may write **ESCAPE** (for example) in the first column: **0**

2. In your `.babelish` file you have to add: `state_column: 0`

3. In your `.babelish` file you have to add: `excluded_states: ["ESCAPE"]`


Then, when you run:
`babelish csv2strings --filename test_data_multiple_langs.csv --langs English:en,German:de, French:fr,Spanish:es`


The parser ignores every line that has ESCAPE in the first column (_column=0_).


***

## Contributions to this file are VERY welcome.