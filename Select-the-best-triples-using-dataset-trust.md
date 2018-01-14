Suppose you have a knowledge base populated with:

```
@prefix  schema: <http://schema.org/> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix  : <http://exemple.com/> .

:ds1 {
    :company1 schema:legalName "Company 1 legal name 1".
    :company1 schema:alternateName "Company 1 alternate name 1".
    :company2 schema:legalName "Company 2 legal name 1".
    :company2 schema:alternateName "Company 2 alternate name 1".
}

:ds2 {
    :company1 schema:legalName "Company 1 legal name 2".
    :company1 schema:alternateName "Company 1 alternate name 2".
    :company2 schema:legalName "Company 2 legal name 2".
    :company2 schema:alternateName "Company 2 alternate name 2".
}

:ds3 {
    :company1 schema:legalName "Company 1 legal name 3".
    :company1 schema:alternateName "Company 1 alternate name 3".
    :company2 schema:legalName "Company 2 legal name 3".
    :company2 schema:alternateName "Company 2 alternate name 3"
}

:otherData {
    :company1 a schema:LocalBusiness.
    :company2 a schema:LocalBusiness.

    :ds3 :trust 1 .
    :ds2 :trust 0.9 .
    :ds1 :trust 0.8 .  

    schema:LocalBusiness a sh:NodeShape ;
        sh:property [
          sh:path schema:legalName ;
          sh:maxCount 1 
        ] 
    .
}
```

Then, you can extract the best value for all properties with cardinality <=1 with a query like this:
```
PREFIX schema: <http://schema.org/> 
PREFIX sh: <http://www.w3.org/ns/shacl#>
PREFIX : <http://exemple.com/>

SELECT ?s ?p ( SAMPLE(?o) AS ?selectedValue) WHERE {
  
  GRAPH ?g {?s ?p ?o}
  ?g :trust ?trust
  FILTER (?trust >= ?maxTrust)
  
  # this calculates the max trust available in triples with a property with a cardinality <= 1
  {
    SELECT ?s ?p ( MAX(?trust) as ?maxTrust) WHERE {
    
        # this selects all properties with cardinality <= 1 according to SHACL schema
        {
            ?s a ?type.
            ?type a sh:NodeShape; sh:property ?shapeProperty.
            ?shapeProperty sh:path ?p; sh:maxCount 1 .
        }
      
        GRAPH ?g {?s ?p ?o}
        ?g :trust ?trust
    } GROUP BY ?s ?p 
  }
  
} GROUP BY ?s ?p
```
Obtaining following solutions:

| s                             | p                | selectedValue          |
|-------------------------------|------------------|------------------------|
| <http://exemple.com/company1> | schema:legalName | Company 1 legal name 3 |
| <http://exemple.com/company2> | schema:legalName | Company 2 legal name 3 |

Note that projection
```
SELECT ?s ?p ( SAMPLE(?o) AS ?selectedValue) WHERE {
 ...
} GROUP BY ?s ?p
```
Selects a random value form a list of equally trusted values.

**N.B. could be optimized?**