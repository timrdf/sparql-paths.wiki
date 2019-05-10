Welcome to SPARQL Paths, a course / tutorial for learning the RDF query language.

This course is intended for professionals outside of the Computer Science field, and I will try to minimize assumptions on the amount of experience that students need in order to follow the course. I'll try to be plain in language and both practical and approachable in the examples.

The [[Resource Description Framework]] is a data model. It can be used to represent things in the world by linking nodes to form a graph. The best kind of RDF graphs uses http URLs to name the things that you want to talk about. Using http URLs in your data is awesome because it lets anybody that is working with your data to quickly and easily find out more information about what you're talking about -- all they have to do is click the link and use their Web browser to find out more about what you wanted to say about it.

For example, let's say that I'd like to tell you that I like pineapple upside down cake. To do that, I need to mention me, pineapple upside down cake, and "liking" something. I can do that by asserting the following RDF triple:

    <http://purl.org/twc/id/person/TimLebo> 
       <tag:timrdf@gmail.com,2019-05-09:food/likes> 
          <https://en.wikipedia.org/wiki/Upside-down_cake> .

Equivalently, I could make the following RDF triple to say the same thing, but doing so would not be as good as the triple above for a variety of practical reasons that I'd like to [[discuss later|Choosing the best IRIs]]. What is common in both the triple above and the one below is that they have a **subject** (me), a **predicate** (the liking of something by someone), and the **object** (cake!).

    <http://example.org/i> 
       <http://example.org/vocab/likes> 
          <http://example.org/vocab/Upside-down_cake> .

Guess what!? I also like beer, so I can say this second thing about myself using a second triple:

    <http://purl.org/twc/id/person/TimLebo> 
       <tag:timrdf@gmail.com,2019-05-09:food/likes> 
          <https://en.wikipedia.org/wiki/Upside-down_cake>,
          <http://dbpedia.org/resource/Beer> .

I should also probably say a bit more about myself, like that I'm a person, I have a nickname that I go by, and that I know some other people:

    <http://purl.org/twc/id/person/TimLebo> 
       a <http://xmlns.com/foaf/0.1/Person>;
       <http://xmlns.com/foaf/0.1/nick> "Tim";
       <http://xmlns.com/foaf/0.1/knows> 
          <http://kasei.us/about/foaf.xrdf#greg>,
          <http://purl.org/twc/id/person/NicholasDelRio>;
       <tag:timrdf@gmail.com,2019-05-09:food/likes> 
          <https://en.wikipedia.org/wiki/Upside-down_cake>,
          <http://dbpedia.org/resource/Beer> .

I should also say a bit more about the people that I know and the things that I like so that you and others can learn more about me by learning how I relate to all of those things:

    <http://kasei.us/about/foaf.xrdf#greg> 
       a <http://xmlns.com/foaf/0.1/Person>;
       <http://xmlns.com/foaf/0.1/nick> "Greg";
       <http://xmlns.com/foaf/0.1/based_near> 
          <http://dbpedia.org/resource/California>;
       <tag:timrdf@gmail.com,2019-05-09:food/likes> 
          <http://dbpedia.org/resource/Beer> .

    <http://purl.org/twc/id/person/NicholasDelRio> 
       a <http://xmlns.com/foaf/0.1/Person>;
       <http://xmlns.com/foaf/0.1/nick> "Nick";
       <http://xmlns.com/foaf/0.1/based_near> 
          <http://dbpedia.org/resource/New_York>;
       <tag:timrdf@gmail.com,2019-05-09:food/likes> 
          <http://dbpedia.org/resource/Beer> .

URLs are awesome b/c they link to more data, but they're a bit of a headache to read when you start to get lots of triples. So, **prefixes** can be used to abbreviate common namespaces. Using prefixes, we can rewrite the same triples about my friends in a way that's a bit more readable:

    @prefix foaf: <http://xmlns.com/foaf/0.1/> .
    @prefix dbp:  <http://dbpedia.org/resource/> .

    <http://kasei.us/about/foaf.xrdf#greg> 
       a foaf:Person;
       foaf:nick "Greg";
       foaf:based_near 
          dbp:California;
       <tag:timrdf@gmail.com,2019-05-09:food/likes> 
          dbp:Beer .

    <http://purl.org/twc/id/person/NicholasDelRio> 
       a foaf:Person;
       foaf:nick "Nick";
       foaf:based_near
          dbp:New_York;
       <tag:timrdf@gmail.com,2019-05-09:food/likes> 
          dbp:Beer .

If we see some commonalities among the places where my friends live and the things that we like, we could relate them with more triples like those shown below. We can also start grabbing and reusing URLs that others have already defined and published on the Web for us to find.
    
    @prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix dbp:   <http://dbpedia.org/resource/> .
    @prefix food:  <http://data.lirmm.fr/ontologies/food#> .
    @prefix bevon: <http://rdfs.co/bevon/> .
    @prefix gn:    <http://www.geonames.org/ontology#> .

    dbp:Beer rdfs:subClassOf bevon:AlcoholicBeverage .
    dbp:Beer rdfs:subClassOf bevon:AlcoholicBeverage .
    bevon:AlcoholicBeverage rdfs:subClassOf food:Food .
    dbp:Upside-down_cake    rdfs:subClassOf food:Food .

    dbp:New_York   gn:parentFeature <http://www.geonames.org/6252001/> .
    dbp:California gn:parentFeature <http://www.geonames.org/6252001/> .

    <http://www.geonames.org/6252001/> rdfs:label "United States"@en .

[[Installing a triple store]]

<a href="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/graphdb-spoc-table.png"><img src="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/graphdb-spoc-table.png"/></a>