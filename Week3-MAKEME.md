# Homework week 1
This homework is divided into several exercises. Please submit each exercise in a separate folder.

## Exercise 1 : Normal forms

Hack Your Future is building a new website and we need your help. This is the data we want to show for each course/class.

![class data](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/abbed214-e743-484c-b14e-e03c00d25f72/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAT73L2G45KJLRNO5I%2F20191126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20191126T103540Z&X-Amz-Expires=86400&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDgaCXVzLXdlc3QtMiJHMEUCIB52U24JY448x3BKC%2Fd5wh37Mo1f5LsiQVHmAPxcT%2FJ6AiEA179l%2B065GhQElNva%2FhIckfT9K%2By7mnNPY7EzlMlaj%2Fsq0gIIcRAAGgwyNzQ1NjcxNDkzNzAiDEaM7OYph0avCOVPAyqvAqu80g7nU4ciCF90VwLblmp%2BOwOXI28nRxbPt0NJWBqhJ1bttMp8iUuPFT%2BqVTJPSsDplli%2F%2BwJUtX8kTJjzwvXUp8%2FIFO6ROTEqlscz3mqJgsmTOmNY4mJ92XMNsyM0M%2BSh7A9XPa9DZvrIwk0u1XwNgtWBgM4%2BR5jX6yhUJAASriromSonIPYuHPxq9kUt9E0L1kXWsca0jRZPSZi3mcUUyWT3uuAqfx2A2wmkblE3DBQcYlNwq7iyynvNq4J5kPc6x5EfMpps2gOKV5y4Vep7vzFba4UyEnJo3t5Tsgup69%2BZx0o3YDxP2uTXX6CV784an2wlNPuGo6H8%2FW5MRMWiPGzChAl04o5UeYfrEVbyOkbrBA%2BE8SFYz3NH%2Fcddt10wU%2FYGGonmJXxz4uaSWzCEqvPuBTrNAhxjUuCSuTOsrGsITrGV2FpTDpNY%2BJDnqO%2FEBa%2BE%2BQfzxFAWq9iSmW5wvrGtsIlZ%2Bd6DokHnyh7GIU%2F56%2F5eanM32t%2F3RpFdeA8dl8yKHKsGOic6FvwERT8FFrQPSSpLbTjGN9QRqbET%2B5t%2B0yiqsiI5mU3ADsd%2FT50Ju3FHs6OJ3JP7oDygaoHjOm1%2B1NtDQ6LGkcqGBZgVEjGwTVvwtTmqOuHaHOGRze6UDZfbH%2Bvwi%2Fss93v8wzaQnSbuDsRBQ9kUic8vdYURfe3lbOhGnDJUT8N2T2skmSb7CvyKc52hbsR%2B4Xsi6bUS3rjP5hOlTOfLV1zfftnu%2FsSDQ3%2BHTTHjLkX7wT2%2FIMbGq4e%2FQjRwuP69N%2B1XIN6CBztkqmtzaiED8OAUPoznCpBXdtRGLbtSgHU8QWTi1Dw1%2F3Wa7XVsf07JjCD2hKapqhdFDQ%3D%3D&X-Amz-Signature=552643b86db4856e54dcd28b6e02da43b4749e01eb2f3aabd6be8cd39d1e90d5&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

The idea was to create two tables: `class(id, description, numberofstudents, startdate, teacherid, teachername, teacheremail)` and `students(id, name, grade)`.

Can you help us to normalize the database? Write a single javascript file with commands to create the tables for the database and insert the data from the example above.

## Exercise 2 : Transactions

## Exercise 3 : SQL injection

Write a node-JS program to
1. create a database `company`
2. create a table `Employees` with at least the following fields (`emp_no, emp_name, salary, reports_to,`).
3. create a table `Departments` with at least the following fields (`dept_no, dept_name, manager`)
4. Create a table `Projects` with at least the following fields (`proj_no, proj_name, starting_date, ending_date`)

* **You are encouraged to add more fields for all tables.**
* Insert 10-20 rows in each table with relevant fields. 
* You can either write queries in a text file and upload the text file
* You can also take the `SQL dump` of the `company` database and submit the `dumpfile.sql` (recommended).

## Part 2 : Select queries on the "world" database
For this part of the homework, use the `world.sql` file in the `week1` folder.
The `world.sql` is an SQL dump which is a list of SQL commands.
Thes commands create the `country` and `city` tables and insert a lot of values in them.
Now you can, write SQL queries on this database.

```
Write a node-JS program to query (using select statements) the world database to answer following questions
1. What are the names of countries with population greater than 8 million
2. What are the names of countries that have “land” in their names ?
3. What are the names of the cities with population in between 500,000 and 1 million ?
4. What's the name of all the countries on the continent ‘Europe’ ?
5. List all the countries in the descending order of their surface areas.
6. What are the names of all the cities in the Netherlands?
7. What is the population of Rotterdam ?
8. What's the top 10 countries by Surface Area ?
9. What's the top 10 most populated cities?
10. What is the population of the world ?
```

* You can submit **one** `queries.js` that contains all ten queries.
