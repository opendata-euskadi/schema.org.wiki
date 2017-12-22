Jorge ha creado este JSON-LD con Jena, completamente válido para [Google](https://search.google.com/structured-data/testing-tool):

```
{
  "@graph" : [ {
    "@id" : "http://euskadi.eus/AlexLara",
    "@type" : "http://schema.org/Person",
    "http://schema.org/address" : {
      "@id" : "http://es.euskadi.eus/id/public-sector/place/GeoCoordinates/bilbao-biblioteca-municipal-de-irala",
      "@type" : "http://schema.org/PostalAddress",
      "http://schema.org/addressCountry" : "ES",
      "http://schema.org/addressLocality" : "Donosti",
      "http://schema.org/addressRegion" : "Gipuzkoa",
      "http://schema.org/postalCode" : "3333",
      "http://schema.org/streetAddress" : "Callle"
    },
    "http://schema.org/colleague" : [ "Juan", "Pepe" ],
    "http://schema.org/name" : "Alex Lara"
  } ]
}
```

A pesar de tener un "null graph", si al subirlo a Blazegraph lo asignamos a un Named Graph, queda todo bien:

```
POST http://172.16.0.81:58080/blazegraph/namespace/tests-json-ld-NOGRAPH/sparql?context-uri=http://euskadi.eus/graph/web
Content-Type:application/ld+json
(Binary)
```