# Overview
The database is going to be somewhat complex. Over time, it will become more difficult to keep track of how things are interwoven. This page will track each table, it's purpose, and the general overall pattern one should see in the database.

# Tables
## Organization Table
**Attributes:** organization_id, name, street_number, street_name,  city, state, zip
### Associated Tables
**organization_persons** - Association table to tie people to the organization
**organization_persons_roles** - Associate people's roles within an organization
**organization_roles** - An unbound table that lists the organization roles