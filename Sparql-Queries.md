Sample Queries for the Auckland Museum Sparql Endpoint


## Find the copyright status of objects in the collections
```
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX ecrm: <http://erlangen-crm.org/current/>
select ?copyright ?count(count(?x) as ?count) where { 
  
  #Uncomment to limit search to Documentary Heritage#
  #?x rdf:type <http://erlangen-crm.org/current/E84_Information_Carrier>.
  	
  #Uncomment to limit search to Natural Sciences#
  #?x rdf:type <http://erlangen-crm.org/current/E20_Biological_Object>.
  
  #Uncomment to limit search to Human History#
  #?x rdf:type <http://erlangen-crm.org/current/E22_Man-Made_Object>.
  
  ?x ecrm:P138_has_representation/ecrm:P75_possesses/rdf:value ?copyright.
  }
Group by ?copyright 
```