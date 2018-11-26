MongoDB provides the ability to import data to your collections, for more information about it please go [here](https://docs.mongodb.com/guides/server/import/). 

#### Command to load categories:

```bash
mongoimport --db jugoterapia --collection category \
          --authenticationDatabase jugoterapia --username <username> --password <password> \
          --drop --file categories.json
```

#### Command to load beverages:

```bash
mongoimport --db jugoterapia --collection beverage \
          --authenticationDatabase jugoterapia --username <username> --password <password> \
          --drop --file beverages.json
```