Sample Queries for the Auckland Museum Sparql Endpoint


## Find the copyright status of objects in the collections
```
PREFIX rdf:<http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX ecrm: <http://erlangen-crm.org/current/>
select ?copyright ?count(count(?x) as ?count) where { 
  
  #Uncomment to limit search to Documentary Heritage#
  #?x rdf:type ecrm:E84_Information_Carrier.
  	
  #Uncomment to limit search to Natural Sciences#
  #?x rdf:type ecrm:E20_Biological_Object.
  
  #Uncomment to limit search to Human History#
  #?x rdf:type ecrm:E22_Man-Made_Object.
  
  ?x ecrm:P138_has_representation/ecrm:P75_possesses/rdf:value ?copyright.
  }
Group by ?copyright 
```


## Count of Ranks in WWII
````
PREFIX am:<http://collections.aucklandmuseum.com/ontology/core/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 

SELECT ?rank (count (?person) as ?count) where
 {
  
 ?person am:keywords "World War II, 1939-1945/War".
 ?person am:embarkation/am:rankOnEmbarkation ?rank

}
group by ?rank
````

## Count of Tonnage, Horses, men and officers onboard WW1 transport ships/

````
PREFIX am:<http://collections.aucklandmuseum.com/ontology/core/>
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
SELECT * WHERE {
?a rdf:type am:Event.
?a am:transportShip/rdf:value ?ship.
?a am:grossTonnage ?Tonnage.
?a am:numberOfHorsess ?horse.
optional { ?a am:numberOfMen ?men;}
optional { ?a am:numberOfOfficers ?officers;}
} 
````