Backend for å administrere og populere Opensearch-index som brukes i søk på nav.no.

Eksponerer endepunkter for å indeksere innhold, hente ut alt innholdet for et team og hente ut enkeltinnhold for et team.

Merk at det i praksis er kun ett team (vårt eget) som indekserer innhold per i dag, men vi har lagt opp til at andre teams potensielt skal kunne indeksere innholdet sitt til vår søkeindeks.

# Felter i indeks
- **id**: 
- **teamOwnedBy**: 
- **href**: 
- **title**: 
- **ingress**: 
- **text**: 
- **allText**: 
- **type**: 
- **createdAt**: 
- **lastUpdated**: 
- **sortByDate**: 
- **audience**: 
- **language**: 
- **fylke**: 
- **metatags**: 
- **languageRefs**: 

# Tekstanalyse ved indeksering

## Synonymer
