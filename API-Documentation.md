# Clubs

***

# Gymmases

***

# Equipes

***

# Calendars

## http://api.volley34.fr/v1/calendars
Retourne l'ensemble des évènements Volley34 (hors matchs)

### Options

#### Les filtres génériques :
* **?filter=next** : Retourne les évènements à venir
* **?filter=past** : Retourne les évènements passés
* **?filter=month&value={{mois}}** : Retourne les évènements du mois numéro `{{mois}}`
* **?filter=week&value={{semaine}}** : Retourne les évènements de la semaine `{{semaine}}`

#### Les filtres spécifiques (pouvant compléter les filtres génériques) :
* **equipe={{equipe}}** : Retourne les évènements d'une équipe (public et privés) 
* **club={{club}}** : Retourne les évènements d'un club (public et privés)
* **min={{date}}** : Retourne les évènements après {{date}} 
* **max={{date}}** : Retourne les évènements avant {{date}}
* **matchs=true/false** : Retourne les évènements de type match

Note: un évènement privés n'est visible pas que si l'équipe ou le club est précisé

## http://api.volley34.fr/v1/calendars/{{id}}

Retourne l'évènement correspondant à {{id}}

## http://api.volley34.fr/v1/calendars/{{id}}/ical

Retourne l'ical de l'évènement correspondant à {{id}}

***

# Classements 

***

# Matchs

***

# Résultats

