# Mini tutoriel SQLite3

## Mise en place
Installer la gem sqlite3 avec `gem install sqlite3` <br/>
Dans un terminal tester la bonne installation en tappant `sqlite3`

## Créer un base en console
Tapper `sqlite3 nom_database.db` dans un terminal

## SQLite3 avec Ruby 
### Bloc de connection avec la base :
Créer une nouvelle BdD et établir la connection ==> `var_co = SQLite3::Database.new "nom_database.db"`<br/>
Ouvrir une connexion avec une BdD déjà existante ==> `var_co = SQLite3::Database.open "nom_database.db"`<br/>
<br/>
Toujours fermer la connection avec la BdD ==> `var_co.close`

### Récupérer les exceptions en cas d'erreurs  :
Encadrer les commandes de SQLite3 par : 
```
begin
  ...
rescue SQLite3::Exception => e
  puts e
end
```
