Welcome to SPARQL Paths, a course / tutorial for learning the RDF query language.

This course is intended for professionals outside of the Computer Science field, and I will try to minimize assumptions on the amount of experience that students need to follow the course. I'll try to be plain in language practical and approachable in examples.

The [[Resource Description Framework]] is a data model. It can be used to represent things in the world by linking nodes to form a graph. The best kind of RDF graphs uses http URLs to name the things that you want to talk about. Using http URLs in your data is awesome because it lets anybody that is working with your data to quickly and easily find out more information about what you're talking about -- all they have to do is click the link and use their Web browser to find out more about what you wanted to say about it.

For example, let's say that I'd like to tell you that I like pineapple upside down cake. To do that, I need to talk about me, pineapple upside down cake, and "liking" something. I can do that by asserting an RDF triple:

    <http://purl.org/twc/id/person/TimLebo> 
       <tag:timrdf@gmail.com,2019-05-09:food/likes> 
          <https://en.wikipedia.org/wiki/Upside-down_cake> .

Can't use http://contextus.net/ontology/ontomedia/ext/common/trait#likes
Can't use http://purl.org/spar/cito/likes
Can't use http://purl.org/net/soron/likes
Just gave up and made my own.

[[Installing a triple store]]