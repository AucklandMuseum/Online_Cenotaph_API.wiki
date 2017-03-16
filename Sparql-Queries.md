Sample Queries for the Auckland Museum Sparql Endpoint


## Find the copyright status of objects in the collections
```
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX ecrm: <http://erlangen-crm.org/current/>
select ?copyright ?count(count(?x) as ?count) where { 
?x ecrm:P138_has_representation/ecrm:P75_possesses/rdf:value ?copyright.
  }
Group by ?copyright 
```