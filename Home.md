Welcome to the BudFlix wiki!

# Database Schema

## `strain`
| Column name | Data type | Details |
|   :---      |     :---:      |  :---: |
| `strain_id`   | integer     | Primary Key    |
| `name`    | string      | Indica, Sativa or Hybrid      |
| `type_id`    | integer      | Foreign Key to type table      |