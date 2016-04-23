# Mini tutoriel SQLite3

## Mise en place
Installer la gem sqlite3 avec `gem install sqlite3` <br/>
Dans un terminal tester la bonne installation en tappant `sqlite3`
Ajouter au début d'un script ruby `require sqlite3`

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
###Préparer une requête et l'exécuter :
```
var_req = var_co.prepare " ...code_sql... "
var_req.bin_param param1, param2, ...
var_return = var_req.execute
var_req.close
```
Ne pas oublier de faire un `.close` sur la requête

###Parcourir ce qui est retourné par une requête
1. `while row = var_return.next` <br/>
2. `var_return.each doo |row|` <br/>
3. `for var_return in var_return`

###Récupérer les valeurs par nom de colonne
Ajouter en dessous de la déclaration de la connexion à la BdD `var_co.results_as_hash = true`
On peut alors récupérer les valeurs de la façon suivante :<br/>
```
var_return.each do |row|
    puts row['col_name']
end
```
###Transaction
Syntaxe pour réaliser des transactions :<br/>
```
begin
   var_co.transaction
      ...
      ...différentes actions ...
      ...
   var_co.commit
rescue
   var_co.rollback
end
```

