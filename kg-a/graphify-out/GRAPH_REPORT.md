# Graph Report - kg-a  (2026-12-08)

## Corpus Check
- Corpus is ~5,352 words - fits in a single context window. You may not need a graph.

## Summary
- 506 nodes · 512 edges · 7 communities
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Africa
- Asia
- Europe
- North America
- Oceania
- South America
- Dataset & Sources

## God Nodes (most connected - your core abstractions)
1. `Asia` - 57 edges
2. `Africa` - 57 edges
3. `Europe` - 55 edges
4. `North America` - 39 edges
5. `Oceania` - 28 edges
6. `South America` - 14 edges
7. `Info sheet` - 10 edges
8. `South Africa` - 4 edges
9. `Tokelau` - 4 edges
10. `countries.xlsx` - 3 edges

## Surprising Connections (you probably didn't know these)
- `Info sheet` --references--> `Africa`  [EXTRACTED]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 0_
- `Info sheet` --references--> `Asia`  [EXTRACTED]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 1_
- `Info sheet` --references--> `Europe`  [EXTRACTED]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 2_
- `Info sheet` --references--> `North America`  [EXTRACTED]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 3_
- `Info sheet` --references--> `Oceania`  [EXTRACTED]
  graphify-out/converted/countries_22812207.md → graphify-out/converted/countries_22812207.md  _Bridges community 6 → community 4_

## Communities (7 total, 0 thin omitted)

### Community 0 - "Africa"
Cohesion: 0.02
Nodes (119): Algeria, Africa, Algiers, Angola, Luanda, Benin, Cotonou, Porto-Novo (+111 more)

### Community 1 - "Asia"
Cohesion: 0.02
Nodes (114): Abkhazia, Asia, Sukhumi, Afghanistan, Kabul, Armenia, Yerevan, Azerbaijan (+106 more)

### Community 2 - "Europe"
Cohesion: 0.02
Nodes (104): Europe, Albania, Tirana, Andorra, Andorra la Vella, Austria, Vienna, Belarus (+96 more)

### Community 3 - "North America"
Cohesion: 0.03
Nodes (79): Anguilla, North America, The Valley, Antigua and Barbuda, St. John's, Aruba, Oranjestad, Bahamas (+71 more)

### Community 4 - "Oceania"
Cohesion: 0.04
Nodes (53): American Samoa, Oceania, Pago Pago, Australia, Canberra, Cook Islands, Avarua, Fiji (+45 more)

### Community 5 - "South America"
Cohesion: 0.07
Nodes (28): Argentina, South America, Buenos Aires, Bolivia, La Paz, Sucre, Brazil, Brasília (+20 more)

### Community 6 - "Dataset & Sources"
Cohesion: 0.22
Nodes (9): countries.xlsx, Population sheet, Area sheet, Info sheet, Wikipedia: List of countries and dependencies by population, Wikipedia: List of countries and dependencies by area, Wikipedia: List of sovereign states and dependent territories by continent, Wikipedia: List of countries and dependencies by population (United Nations) (+1 more)

## Knowledge Gaps
- **257 isolated node(s):** `Wikipedia: List of countries and dependencies by population`, `Wikipedia: List of countries and dependencies by area`, `Wikipedia: List of sovereign states and dependent territories by continent`, `Wikipedia: List of countries and dependencies by population (United Nations)`, `Wikipedia: List of national capitals` (+252 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 257 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Info sheet` connect `Dataset & Sources` to `Africa`, `Asia`, `Europe`, `North America`, `Oceania`, `South America`?**
  _High betweenness centrality (0.712) - this node is a cross-community bridge._
- **What connects `Wikipedia: List of countries and dependencies by population`, `Wikipedia: List of countries and dependencies by area`, `Wikipedia: List of sovereign states and dependent territories by continent` to the rest of the system?**
  _257 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Africa` be split into smaller, more focused modules?**
  _Cohesion score 0.01680672268907563 - nodes in this community are weakly interconnected._
- **Why does `Africa` connect `Africa` to `Dataset & Sources`?**
  _High betweenness centrality (0.413) - this node is a cross-community bridge._
- **Should `Asia` be split into smaller, more focused modules?**
  _Cohesion score 0.01785437043937277 - nodes in this community are weakly interconnected._
- **Why does `Asia` connect `Asia` to `Dataset & Sources`?**
  _High betweenness centrality (0.380) - this node is a cross-community bridge._
- **Should `Europe` be split into smaller, more focused modules?**
  _Cohesion score 0.019230769230769232 - nodes in this community are weakly interconnected._