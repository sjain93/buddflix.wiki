Welcome to the BudFlix wiki!

# Database Schema

## `strain`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `strain_id`   | integer     | Primary Key |
| `name`    | string      | Name of the strain  |
| `type_id`    | integer      | Foreign Key to type table |

* `name` data is being populated from [strains API](http://strains.evanbusse.com/)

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

## `category`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `category_id`   | integer     | Primary Key |
| `name`    | string      | Positive, Negative, Medicinal  |

* `category` has a **one to many** relationship with the `effect` table