# How to contribute links

In order to successfully contribute your links follow the guidelines, modalities and structure as it is described here

## The DBpedia-Links Lifecycle 
![DBpedia Links Lifecycle](http://i.imgur.com/PR8ziH0.png)

## How to

Please do a GitHub pull request to allow us to check your contribution.

1. Choose an appropriate folder:
    * `links/dbpedia.org` - for links from the main [DBpedia namespace](http://dbpedia.org/resource)
    * `links/xxx.dbpedia.org` - for links from a subdomain of DBpedia, e.g. http://nl.dbpedia.org
    * `links/other` - for other links
2. We are linking by domain and subdomain, so please have a look whether your domain/subdomain already exists. Examples are:
    * `viaf.org` - `links/dbpedia.org/viaf.org`
    * `lobid.org` - `links/dbpedia.org/lobid.org`
    * `lobid.org` - `links/xxx.dbpedia.org/de/lobid.org`
3. Submit the links. Please note that in this repo you can submit one of the following:
    * a download link to a dump with the links (**N-Triples**, **one** triple per line, DBpedia URL as **subject**, if larger then 200.000 triples ~20MB, use bzip2 compression) 
    * submits the links file along with the contribution (If the linkset is supplied via a download link, then the link should be provided in the **metadata** file)
    * a script which can be used to re-generate the linkset (a script will usually download and unpack the files, but in some cases a script could implement a more advanced logic for generation of the links. Typically a **bash** script)
    * a **SPARQL** endpoint from where they can be retrieved. In this scenario, the user should provide a SPARQL endpoint and a **CONSTRUCT** query within the metadata file
    * a **patch** which provides all needed update information

## Contribution Structure

Within in folder mentioned in 2. please adhere to the following structure:
* `metadata.ttl` - a metadata linkset file
* `README.md` - a brief description of the linkset
* `scripts/` - (optional) a folder containing a script that produces a linkset
* `name_links.net` or `name_links.nt.bz2` - (optional) a file containing the links
* `patches/` - (optional) a folder containing patches including whitelists and / or blacklists of links