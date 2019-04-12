Welcome to the BudFlix wiki!

# Database Schema

## `strain`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `strain_id`   | integer     | Primary Key |
| `name`    | string      | Name of the strain*  |
| `type_id`    | integer      | Foreign Key to type table |

* `name` data is being populated from [strains API](http://strains.evanbusse.com/)