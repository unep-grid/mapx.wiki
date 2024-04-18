## Introduction

The MapX join tool, developed in 2024, addresses a specific user requirement: the ability to seamlessly integrate tabular statistical data with map visuals using reference geometries such as UNMap, which offers authoritative administrative boundaries recognized by the UN. By leveraging joins within MapX, users can efficiently combine datasets without duplicating information, thus optimizing database storage space and maintenance. This approach ensures data integrity while empowering users to enrich their geospatial datasets with additional attributes from tabular sources.

## SQL joins

A SQL join is an operation that combines data from two or more tables in a relational database based on a related column between them. This operation allows to fetch data from multiple tables in a single query, providing a unified view of the data.

### Types of joins

There are several types of joins in SQL, each with its specific use cases. Four types have been implemented in the MapX join tool:

1. **Inner Join**: This is the most common type of join. It returns only the rows that have matching values in both tables. For example, if you join a table of customers with a table of orders, it will return only customers who have placed an order.

2. **Left Join (or Left Outer Join)**: This type of join returns all rows from the left table and the matching rows from the right table. If there is no match in the right table, it will return NULL for the columns from the right table.

3. **Right Join (or Right Outer Join)**: This is the opposite of a left join. It returns all rows from the right table and the matching rows from the left table. If there is no match in the left table, it will return NULL for the columns from the left table.

4. **Full Join (or Full Outer Join)**: This type of join returns all rows from both tables, matching rows where possible. If there is no match in either table, it will return NULL for the columns from the table that doesn’t have a match.

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/a9ef8f50-806a-46b5-b2de-64d083a01f62">
  <br>
  <i>Types of SQL joins (source: knoldus.com)</i>
</p>

### Why joins are useful

- **Combining Data**: Joins allow you to combine data from different tables into a single result set, providing a more comprehensive view of your data.

- **Flexibility**: By using different types of joins, you can control which data is included in the final result set, tailoring the output to your specific needs.

- **Data Integrity**: Joins enable you to maintain relationships between tables, which is important for ensuring data integrity and consistency.

- **Avoiding Data Duplication**: By using joins with a set of reference tables for geometry (e.g., countries, regions, administrative units at level 1 and 2), you can avoid duplicating data in the database. This approach saves storage space and helps maintain data integrity by having a single source of truth for each geometry reference.

- **Adding Geometry Columns**: In a cartographic application such as MapX, you may want to join a tabular dataset with a geospatial dataset to add a geometry column. This allows you to visualize tabular datasets in the map and/or to integrate additional attributes into your geospatial data, making it richer and more informative.

## The table join tool in MapX

In MapX, users can now generate new vector data sources by performing joins between two or more existing data sources, whether they are vector or tabular. These join-type sources are stored within the MapX database and function like any other vector source once published in your project. The management of source settings, including access and editing rights, downloading permissions, metadata, and the creation of vector views based on join-type sources, follows identical procedures. However, two important points require attention:

1. Activation of downloading for a join-type source is contingent upon enabling the download option for all sources comprising it.

2. To modify the attribute table of a join-type source, edits must be made on the tabular/vector sources that constitute the join. Any changes made to these sources will be automatically propagated to the join-type source.

### Create/edit a table join

The following section will guide you through the process of creating/editing a join-type source, along with providing key insights into their functionality.

⚠ Access to these tools is restricted to users with at least publisher rights within the project.

#### Base source vs join item(s)

Before delving into the details, it's crucial to grasp a fundamental concept of this tool: the distinction between **Base Source** and **Join Item(s)**:

1. **Base Source**: This serves as the foundational data source whose geometry column is utilized in the creation of the join-type source. The geometry column from the base source is seamlessly integrated into the join-type source. Notably, only one geometry column can be integrated, so it's imperative to choose the base source wisely.

2. **Join Item(s)**: These encompass tabular or vector sources, whereby some or all attributes are joined to the base source. If a vector source is chosen, its geometry column will be automatically disregarded in the join process. Importantly, multiple join items can be joined to the base table.

Understanding these distinctions is essential for using the tool accurately and achieving the desired join effectively.

#### Step-by-step instructions

The tools for creating/editing a join-type source can be found in the MapX toolbox:

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/8e5cd914-2494-42b3-89cf-683a5af186ac" width="400px">
</p>

Since both tools share the same interface, only the creation process is presented here. Editing follows the same procedure, adhering to the same validity rules.

To begin, please provide a name for the join type source you intend to add to your project. Once you've entered the name, click on the **Create New Join** button to proceed:

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/c21d1d94-97bb-4a26-a2f4-0850166cf6e8" width="300px">
</p>

#### Validation system

Validation within the interface ensures that all necessary fields are filled out correctly and that any errors or mandatory fields are addressed before proceeding. Mandatory fields or errors are prominently displayed at the top of the panel and along the left edge with thin red lines. Until all warnings are resolved within the interface, saving the configuration will not be possible.

<p align="center">
  <img src="https://github.com/unep-grid/mapx/assets/19908801/a9a2dce3-a39b-4dd7-bffa-775376673ebe" width="400px">
</p>







