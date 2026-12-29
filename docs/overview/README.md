# Common Core Ontologies at a glance

![Common Core Ontologies overview: Top level; Mid level: things; Mid level: events and information; Mid level: measures and relations](overview.svg)

Drawn from Common Core Ontologies, develop branch. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (25), Occurrents (11) |
| Mid level: things | Agent (139), Artifact (547), Facility (91), Geospatial (66) |
| Mid level: events and information | Event (327), Time (55), Information Entity (227), Quality (110) |
| Mid level: measures and relations | Units of Measure (168), Currency Unit (129), Extended Relation (33) |

## Relationships on the map

- Artifact → `is carrier of` → Information Entity
- Information Entity → `designates` → Time
- Event → `has participant` → Information Entity
- Agent → `sends` → Event
- Artifact → `located in` → Geospatial

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
