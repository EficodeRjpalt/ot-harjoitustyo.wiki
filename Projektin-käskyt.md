# Testaus #

## Pytest ##
Poetry shellissä:
`pytest src`

## Coverage ##
`coverage run --branch -m pytest src`

`coverage report -m`

`coverage html`

## Pylint ##
`pytest src`

## Autopep8 ##
`autopep8 --in-place --recursive src`

***

# Invoke #

## Käyttö ##
`poetry run invoke <käsky>`

`poetry run invoke --list` <-- käytössä olevat komennot