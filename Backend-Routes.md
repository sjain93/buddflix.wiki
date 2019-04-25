## Backend routes

*Django Rest API serving seeded Strains.api data (hosted locally)

## Frequently used API URIs

* http://localhost:8000/api/ `genre` ? `race` =x where x is the race_id 1,2,3
* http://localhost:8000/api/ `strain` ? `race` =x where x is the race_id 1,2,3

The following APIs will be used following post MVP implementation
* http://localhost:8000/api/ `strain` ?name__icontains=x where x is any keyword that can be searched

## Other API endpoints available for consumption
* http://localhost:8000/api/ `flavour`
* http://localhost:8000/api/ `effect`
* http://localhost:8000/api/ `genre`