# Database Schema
Backend Django REST server will serve `strain` related information for React front end to consume and combine with TMDB API.
## `strain`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `strain_id`   | integer     | Primary Key |
| `name`    | string      | Name of the strain  |
| `race`    | string      | Foreign Key to race table |
| `effects`    | string      | Many to many field |
| `flavours`    | string      | Many to many field |

* `name` data is being populated from [Strains API](http://strains.evanbusse.com/)
* index on `name, unique: true`
* `race` data is maintained by a ForeignKey relationship
* see join tables for Many to Many relationship descriptions


## `race`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `race_id`   | integer     | Primary Key |
| `name`    | string      | Sativa, Indica, Hybrid  |

* `race` has a **one to many** relationship with the `strain` table

## `effect`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `effect_id`   | integer     | Primary Key |
| `name`    | string      | Specific effect entity related to a strain  |
| `category_id`    | integer      | Foreign Key to category table |

* Many `effect` in strain entity
* index on `name, unique: true`

## `category`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `category_id`   | integer     | Primary Key |
| `name`    | string      | Positive, Negative, Medicinal  |

* `category` has a **one to many** relationship with the `effect` table

## `strain_to_effect`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `strain_id`   | integer     | Foreign Key |
| `effect_id`    | integer   | Foreign Key  |

* Join table to facilitate **M2M** relationship between `strain` and `effect`
* **One to many** relationship with `effect`
* **One to many** relationship with `strain`

## `strain_to_flavour`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `strain_id`   | integer     | Foreign Key |
| `flavour_id`    | integer      | Foreign key  |

* Join table to facilitate **M2M** relationship between `strain` and `flavour`
* **One to many** relationship with `effect`
* **One to many** relationship with `flavour`

## `flavour`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `flavour_id`   | integer     | Primary Key |
| `name`    | string      | variety of flavours derived from API  |

* index on `name, unique: true`

## `genre`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `genre_id`   | integer     | Primary Key |
| `name`    | string      | TMDB derived genres  |
| `tmdb_id`    | string      | TMDB db id numbers for API call  |
| `race`    | string      | Foreign Key to race table |

* `race` data is maintained by a ForeignKey relationship

***
