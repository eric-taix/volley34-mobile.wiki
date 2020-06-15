# Clubs
## http://api.volley34.fr/v1/clubs
Retourne l'ensemble des évènements Volley34 (hors matchs)
## http://api.volley34.fr/v1/clubs/{{club}}
Retourne les infos du club {{club}}
## http://api.volley34.fr/v1/clubs/{{club}}/creneaux
Retourne les créneaux du club {{club}}
## http://api.volley34.fr/v1/clubs/{{club}}/equipes
Retourne la liste des équipes du club {{club}}
## http://api.volley34.fr/v1/clubs/{{club}}/equipes/{{equipe}} 
Retourne les infos de l'équipe {{equipe}} du club {{club}}
## http://api.volley34.fr/v1/clubs/{{club}}/stats
Retourne les statistiques de  toutes les équipes du club {{club}}
## http://api.volley34.fr/v1/clubs/{{club}}/palmares
Retourne le palmarès du club {{club}}
***
# Gymmases
## http://api.volley34.fr/v1/gymnases
Retourne a liste des gymnases
## http://api.volley34.fr/v1/gymnases/{{gymnase}}
Retourne les infos d'un gymnase
## http://api.volley34.fr/v1/gymnases/{{gymnase}}/creneaux
Retourne les créneaux d'un gymnase
## http://api.volley34.fr/v1/gymnases/villes
Retourne la liste des villes de tous les gymnases
***
# Equipes
## http://api.volley34.fr/v1/equipes
Retourne la liste des équipes 
## http://api.volley34.fr/v1/equipes/{{equipe}}
Retourne les infos d'une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/club
Retourne les infos de club d'une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/creneaux
Retourne les créneaux d'une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/matchs
Retourne les matchs d'une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/competitions
Retourne les compétitions auxquelles est inscrite une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/resultats
Retourne les résultats des matchs d'une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/resultats/{{match}}
Retourne les résultats d'un match d'une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/stats
Retourne les stats d'une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/palmares
Retourne le palmarès d'une équipe
## http://api.volley34.fr/v1/equipes/{{equipe}}/classements
Retourne les classements d'une équipe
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
# Matchs
## http://api.volley34.fr/v1/matchs
Retourne la liste des matchs
## http://api.volley34.fr/v1/matchs/{{match}}
Retourne les infos d'un match
***
# Classements 
## http://api.volley34.fr/v1/classements
Retourne les classements de la saison
## http://api.volley34.fr/v1/classements/{{competition}}
Retourne les classements d'une compétition
## http://api.volley34.fr/v1/classements/{{competition}}/{{division}}
Retourne les classements d'une division
## http://api.volley34.fr/v1/classements/{{competition}}/{{division}}/{{poule}}
retourne les classements d'une poule
## http://api.volley34.fr/v1/classements/equipes/{{equipe}}
retourne les classements d'une équipe
***
# Résultats
## http://api.volley34.fr/v1/resultats
Retourne tous les résultats
## http://api.volley34.fr/v1/resultats/matchs/{{match}}
Retourne le résultat d'un match
## http://api.volley34.fr/v1/resultats/{{competition}}
Retourne tous les résultats d'une compétition
## http://api.volley34.fr/v1/resultats/equipes/{{equipe}}
Retourne tous les résultats d'une équipe
