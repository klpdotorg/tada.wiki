# Disclaimer

This spec is currently being drafted.

# Author

Alok G Singh <mailto:alok@klp.org.in>

# Definitions

- **Master data** is one of _institution_ (school, household, SDMC, etc.), _child_, _provider_ (teacher, SDMC member, etc.) or _boundary information_.

# Problem overview

Traceable raw data is the path that Akshara has chosen to assess the impact of its programmes. Managing this data requires an MIS stack that will keep the data and its relationships in a system that provides a query interface for reporting requirements and update mechanisms to keep the data correct and alive.

# Constraints

The constraints enlisted here are not based on fact. These are the expected situation while forming the partnership and are enlisted here to help define the scope of work for the MVP.

- Partners of KLP are expected to be at varying levels of sophistication and scale. Some may not have a budget head for data management at all. 
- Partners may not have any data collection devices.
- Partners may not have data entry operations.

# Background

There are already been two (and a half) iterations of EMS systems for Akshara. The initial one based on MySQL was developed by EGov exclusively for Akshara. This was then "productised" into a Java and Oracle application by eGov which was used by Akshara but no other customers could be found for it. The second iteration is the current iteration commissioned by Akshara and developed by Mahiti. This system based on Django and is not suitable for use outside Akshara.

# Theory of operation

![Operation](https://hcoop.net/~alephnull/operations.png)

The importer is not a general purpose importer but a custom one for each case. Its function is to map the available data to the current data model.

# Goals

This section is to be read in conjunction with the _Constraints_ section above and can be considered its dual.

- Programme co-ordinators should _not_ have to consult the dev team to create, design and administer an assessment.
- A clear method of assessing utilisation by partners is needed. This is to be able to assign a cost to our operations and in the future guide steps to make this sustainable.
- Any assessment should fit into the schema. The only constraint will be that at least one master data set item should be touched.
- A clear demarcation of ownership of data and legal framework for roles and responsibilities when joining and leaving the partnership.
- Minimise fixed infrastructure costs.

# Functional specification

To be filled in.