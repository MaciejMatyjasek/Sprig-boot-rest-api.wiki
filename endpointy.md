## aby dodac uzytkownika nalezy wykonac request na

http://localhost:8080/person

i przekazać ciało encji

np
{
	"firstName": "Shaggy",
	"lastName": "Kulik",
	"gender": "Female",
	"birthday": [2018,6,22],
	"peselNumber": "19062255478"
}

## Aby usunac uzytkownika

http://localhost:8080/person/delete/2

2 - to przykladowe id uzytkownika

## Abyzaktualizowac uzytkownika

http://localhost:8080/user/1

1 - to przykładowe id uzytkownika

## aby pobrac wszystkich uzytkownikow

http://localhost:8080/person/addAll

i podac cialo np:
[
    {
        "firstName": "Katarzyna",
        "lastName": "Kulik",
        "gender": "Female",
        "birthday": [1993,6,22],
        "peselNumber": "93062288546"
    },
    {
        "firstName": "Mackowski",
        "lastName": "Maciek",
        "gender": "Male",
        "birthday": [2018,6,22],
        "peselNumber": "18062255478"
    },
    {
        "firstName": "Marcin",
        "lastName": "Matyjasek",
        "gender": "Male",
        "birthday": [1992,8,15],
        "peselNumber": "92081523587"
    }
]

## aby pobrac wszystkich uzytkownikow

http://localhost:8080/person/getAll


## aby dodac kontakt nalezy wykonac request

http://localhost:8080/contact/add

i przekazac cialo

## aby pobrac

http://localhost:8080/contact/get/1

gdzie 1 to przykladowy id

## aby zaktualizowac

http://localhost:8080/contact/update/1

gdzie 1 to przykladowy id





