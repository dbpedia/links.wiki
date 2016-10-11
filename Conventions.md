# Conventions

Please adhere to the here described conventions for your contributions.

## README.md
The `README.md` file is very important and should document, who created the links and how the links were created. 

## metadata.ttl
The ´metadata.ttl´ is an imminent part of each contribution, it provides machine-readable descriptions of the linkset contribution. 

Here is a detailed **example**:
```turtle
@prefix dct: <http://purl.org/dc/terms/> .
@prefix void: <http://rdfs.org/ns/void#> .
@prefix dbp: <http://dbpedia.org/property/> .
@prefix ex: <http://example.org> .

<#1 > a void:Linkset ;
    dbp:script <scripts/makeLinks.sh> ;
    dbp:endpoint "http://example.org/sparql" ;
    dbp:constructquery "CONSTRUCT {?b <http://www.w3.org/2002/07/owl#sameAs> ?o} where { ?o <http://www.w3.org/2002/07/owl#sameAs> ?b. FILTER(REGEX(STR(?b),’http://dbpedia.org’)) }" ;
    dbp:ntriplefilelocation <links.nt> ;
dbp:approvedPatch <patches/pat_1/patch.ttl> ;
dbp:approvedPatch <patches/pat_2/patch.ttl> ;
dbp:optionalPatch <patches/opt/unofficial.ttl> ;
dbp:outputFile <out.nt> ;
dbp:updateFrequenceInDays "10" ;
dct:author ex:dave-horn ;
dct:description "These links link DBpedia with the RichData dataset." ;
dct:license <http://creativecommons.org/publicdomain/zero/1.0/ > .
```

## name_links.nt
If you just have the link file, you can submit it to the appropriate folder. The file must:
* be in [N-Triples format](http://www.w3.org/TR/n-triples/)
* have the DBpedia IRI as **subject**
* use either:
    * `owl:sameAs`
    * `skos:{exact|close|...}Match`
    * domain-specific properties such as: http://rdvocab.info/RDARelationshipsWEMI/manifestationOfWork
    * you can submit types (using `rdf:type`) separately in the `types/` folder, see below for more information
* If the file is larger then 200.000 triples or 20MB please compress it by using bzip2

**Example: **
```n-triples
[...]
<http://dbpedia.org/resource/Lardal> <http://www.w3.org/2002/07/owl#sameAs> <http://gadm.geovocab.org/id/2_25145> .
<http://dbpedia.org/resource/Lardaro> <http://www.w3.org/2002/07/owl#sameAs> <http://gadm.geovocab.org/id/3_35304> .
<http://dbpedia.org/resource/Lardirago> <http://www.w3.org/2002/07/owl#sameAs> <http://gadm.geovocab.org/id/3_32118> .
<http://dbpedia.org/resource/Lardjem_District> <http://www.w3.org/2002/07/owl#sameAs> <http://gadm.geovocab.org/id/2_13215> .
<http://dbpedia.org/resource/Larecaja_Province> <http://www.w3.org/2002/07/owl#sameAs> <http://gadm.geovocab.org/id/2_3549> .
<http://dbpedia.org/resource/Laredo,_Cantabria> <http://www.w3.org/2002/07/owl#sameAs> <http://gadm.geovocab.org/id/4_10790> .
<http://dbpedia.org/resource/Laredo,_La_Libertad,_Peru> <http://www.w3.org/2002/07/owl#sameAs> <http://gadm.geovocab.org/id/3_45524> .
[...]
```

##link-specs/
You can submit XML configurations for SILK or LIMES, for SILK examples take a look at [www.geonames.org/link-specs](https://github.com/dbpedia/links/tree/master/links/dbpedia.org/www.geonames.org/link-specs)

##scripts/
This folder should contain a simple script that generates the link file. We are using command-line linux in order to run it. Therefore **bash** would be greatly preferred

**Examples:**

1. Java program started with a shell script:
```shell
#!/bin/sh
#generate links to gadm
#first argument should contain DBpedia endpoint URL, otherwise the default http://dbpedia.org/sparql will be used
java -jar db2gadm.jar $1

#alphabetically sort the triples
sort -u gadm-linksRaw.nt > gadm-links.nt

#remove the initial file
rm gadm-linksRaw.nt
```
2. Shell-script downloading the links:
```shell
#!/bin/bash
# get the data from datahub.io and transform it to the expected links

rapper -i turtle http://lobid.org/download/dumps/DE-605/enrich/2dbpedia.ttl | perl -pe 's|(<.*?>).*(<.*?>).*|\2 <http://rdvocab.info/RDARelationshipsWEMI/manifestationOfWork> \1 .\n\2 <http://www.w3.org/2000/01/rdf-schema#seeAlso> \1 .\n\2 <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://vocab.org/frbr/core#Work> .|' | grep '^<http://dbpedia.org/' | sort -u  > manifestation_links.nt
# validation:
rapper -c -i ntriples manifestation_links.nt
```
3. 
Shell script doing a SPARQL Construct query to retrieve links
```shell

#!/bin/bash
# get the data from a SPARQL endpoint of lobid. Filter to get the
# links to de.dbpedia.org and convert file to utf8 (not really needed
# by now, but may be in future).

curl -L -H "Accept: text/turtle"  --data-urlencode "query=
CONSTRUCT {
    ?o <http://umbel.org/umbel#isLike> ?s .
    ?o  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://xmlns.com/foaf/0.1/Organization> .
}
WHERE {
  graph <http://lobid.org/organisation/> {
  ?s <http://www.w3.org/2000/01/rdf-schema#seeAlso> ?o.
  }
}
LIMIT 50000" http://aither.hbz-nrw.de:8000/sparql/ | grep -v "de.dbpedia" | sort -u > organisation_links_ascii.nt
native2ascii -encoding UTF-8 -reverse organisation_links_ascii.nt ../organisation_links.nt
rm organisation_links_ascii.nt
```

##patches/
A patch can be the removal of invalid triples or the introduction of new triples. You can contribute such updates by providing a so-called ”patch” within the `patches/` folder:
* each patch should be described with a simple metadata description file
* provide whitelist and a blacklist dump file in the N-Triples format
    * Whitelists should contain triples which should be added to the linkset
    * Blacklists should contain invalid triples which should be removed from the linkset

Example of the patch description file:
```turtle
@prefix dct: <http://purl.org/dc/terms/> .
@prefix dbp: <http://dbpedia.org/property/> .

<patch.ttl> a dbp:Patch ;
    dbp:whitelistFile <xx.wl.ttl> ;
    dbp:blacklistFile <xx.bl.ttl> ;
    dct:author <http://example.org/dave-horn> ;
    dct:description "Patch for the RichData." ;
    dct:license <http://creativecommons.org/publicdomain/zero/1.0/> .
```

Detailed patch example:
```turtle
repo:MyPatch a pro:Patch ;
    pro:update [
        a guo:UpdateInstruction ;
        guo:target_subject dbpedia:Achille_Starace ;
        guo:delete [
          owl:sameAs <http://dati.camera.it/ocd/persona.rdf/p9970> ]
    ] ;
    pro:update [
        a guo:UpdateInstruction ;
        guo:target_subject dbpedia:Achille_Starace ;
        guo:insert [
            owl:sameAs <http://dati.camera.it/ocd/persona.rdf/pr11089> ]
    ] ;
    pro:appliesTo <http://example.org/void.ttl> ;
    prov:wasGeneratedBy [
        a prv:DataCreation ;
        prv:involvedActor repo:Author ;
        prv:performedAt "2016-04-20T21:32:52"^^xsd:dateTime  ] .
```

##Submission of alternate classifications

Submit the N-Triples file compressed as bzip2 to the types folder. 

1. create a folder with the domain the types are from 
2. the file should be in N-Triples format and should only contain triples having `rdf:type` as property 

**Example**:
```N-trples
[...]
<http://dbpedia.org/resource/Marino_Defendi> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/SoccerPlayer> .
<http://dbpedia.org/resource/Marino_de_Luanco> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/Club_Organization> .
<http://dbpedia.org/resource/Marino_Lejarreta> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/Athlete> .
<http://dbpedia.org/resource/Marino_Lejarreta> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/Cyclist> .
<http://dbpedia.org/resource/Marin_Or%C5%A1uli%C4%87> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/SoccerPlayer> .
<http://dbpedia.org/resource/Marin_Organic> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/NonProfitOrganization> .
<http://dbpedia.org/resource/Marino_Salas> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/BaseballPlayer> .
<http://dbpedia.org/resource/Marinos_Ouzounidis> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/SoccerCoach> .
<http://dbpedia.org/resource/Marinosphaera> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://umbel.org/umbel/rc/Fungus> .
[...]
```
For the full file you can go [here](https://github.com/dbpedia/links/blob/master/types/umbel.org/umbel_links.nt.bz2)
