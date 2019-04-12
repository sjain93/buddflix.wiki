Welcome to the BudFlix wiki!

# Database Schema
Backend Django REST server will serve `strain` related information for React front end to consume and combine with TMDB API.
## `strain`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `strain_id`   | integer     | Primary Key |
| `name`    | string      | Name of the strain  |
| `type_id`    | integer      | Foreign Key to type table |

* `name` data is being populated from [Strains API](http://strains.evanbusse.com/)
* index on `name, unique: true`

## `type`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `type_id`   | integer     | Primary Key |
| `name`    | string      | Sativa, Indica, Hybrid  |

* `type` has a **one to many** relationship with the `strain` table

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


***
