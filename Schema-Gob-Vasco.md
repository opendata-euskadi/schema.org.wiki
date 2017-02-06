# Introducción

Es interesante seguir el modelo de desarrollo que siguen en Schema.org para mantener un modelo central que sería el "Schema" del Gobierno Vasco. 

Para ello, partiendo del repositorio Schema.org, se hará una versión reducida  de schema que contenga los términos del Gob. Vasco (Persona, Equipamiento, Entidad), pero se aprovechará la infraestructura técnica de Schema ya existente.

# Modelo de desarrollo Schema en Gobierno Vasco

El núcleo de Schema es un documento RDFa (https://github.com/schemaorg/schemaorg/blob/sdo-callisto/data/schema.rdfa, http://schema.org/docs/schema_org_rdfa.html), del que se genera la versión Web (http://schema.org/Person). Schema **es** ese documento: por hacer una analogía con el mundo de la programación, ese documento contiene el código y los comentarios. Eso permite que el desarrollo de Schema se haga sobre GitHub de una manera pública: por ejemplo, cualquier ciudadano puede proponer añadir Evento al dominio de la propiedad Audience (https://github.com/schemaorg/schemaorg/pull/1475/files). Más importante, hay un Schema "Machine Friendly": cualquiera puede extraer el RDF del documento.

# Recrear Schema en local

Para recrear Schema en local (https://github.com/schemaorg/schemaorg/wiki/AppEngine):

* Instalar Python 2.7 y Google AppEngine SDK para Python.
* Clonar el repositorio desde GitHub: https://github.com/schemaorg/schemaorg.
* Dentro del directorio clonado, ejecutar `dev_appserver.py app.yaml`.

Para ver si funciona se puede cambiar el documento RDFa y luego ir a http://localhost:8080, debería reflejar el cambio. 


