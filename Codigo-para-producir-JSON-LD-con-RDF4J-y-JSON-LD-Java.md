```
package lod.eurohelp.es;

import java.io.IOException;

import java.io.StringWriter;
import java.util.HashMap;
import java.util.Map;

import org.eclipse.rdf4j.model.IRI;
import org.eclipse.rdf4j.model.Model;
import org.eclipse.rdf4j.model.ValueFactory;
import org.eclipse.rdf4j.model.impl.SimpleValueFactory;
import org.eclipse.rdf4j.model.impl.TreeModel;

import org.eclipse.rdf4j.model.vocabulary.RDF;
import org.eclipse.rdf4j.rio.RDFFormat;
import org.eclipse.rdf4j.rio.Rio;

import com.github.jsonldjava.core.JsonLdError;
import com.github.jsonldjava.core.JsonLdOptions;
import com.github.jsonldjava.core.JsonLdProcessor;
import com.github.jsonldjava.utils.JsonUtils;

public class JSONLDRDF4J {

    public static void main(String[] args) throws IOException, JsonLdError {

        ValueFactory vf = SimpleValueFactory.getInstance();
        Model model = new TreeModel();

        String schema = "http://schema.org/";
        IRI bibliotecaIrala = vf.createIRI("http://es.euskadi.eus/id/public-sector/service/library/bilbao-biblioteca-municipal-de-irala");
        IRI library = vf.createIRI(schema, "Library");
        IRI name = vf.createIRI(schema, "name");
        IRI image = vf.createIRI(schema, "image");
        IRI geo = vf.createIRI(schema, "geo");
        IRI GeoCoordinates = vf.createIRI(schema, "GeoCoordinates");
        IRI latitude = vf.createIRI(schema, "latitude");
        IRI longitude = vf.createIRI(schema, "longitude");
        IRI address = vf.createIRI("http://es.euskadi.eus/id/public-sector/place/GeoCoordinates/bilbao-biblioteca-municipal-de-irala");
        String latitudeVal = "43.305515";
        String longitudeVal = "-2.640698";

        model.add(bibliotecaIrala, RDF.TYPE, library);
        model.add(bibliotecaIrala, name, vf.createLiteral("Arratzu - Biblioteca Municipal"));
        model.add(bibliotecaIrala, image, vf.createLiteral("https://farm2.staticflickr.com/1588/26471188091_096382e5c3_m.jpg"));
        model.add(bibliotecaIrala, geo, address);
        model.add(address, RDF.TYPE, GeoCoordinates);
        model.add(address, latitude, vf.createLiteral(latitudeVal));
        model.add(address, longitude, vf.createLiteral(longitudeVal));

        StringWriter w = new StringWriter();
        Rio.write(model, w, RDFFormat.JSONLD);
        
        Object jsonObject = JsonUtils.fromString(w.toString());
        Map context = new HashMap();
        JsonLdOptions options = new JsonLdOptions();
        Object compact = JsonLdProcessor.compact(jsonObject, context, options);
        System.out.println(JsonUtils.toPrettyString(compact));
    }
}
```