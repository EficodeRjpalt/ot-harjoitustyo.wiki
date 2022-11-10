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

Jos tehtävän määrittelevän funktion nimi on [snake_case](https://en.wikipedia.org/wiki/Snake_case)-formaatissa, on komentoriviltä suoritettavan tehtävän nimi [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Kebab_case)-formaatissa:
```
from invoke import task

@task
def lorem_ipsum(ctx):
    print("Lorem ipsum")
```

Suoritetaan komentoriviltä muodossa: `poetry run invoke lorem-ipsum`

### Toisistaan riippuvat tehtävät ###
Jos tehtävät ovat toisistaan riippuvaisia, riippuvuus ilmaistaan dekoraattorissa:
```
from invoke import task

@task
def coverage(ctx):
    ctx.run("coverage run --branch -m pytest", pty=True)

@task(coverage)
def coverage_report(ctx):
    ctx.run("coverage html", pty=True)
```