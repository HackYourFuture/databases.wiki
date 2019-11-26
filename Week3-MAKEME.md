# Homework week 3
This homework is divided into several exercises. Please submit each exercise in a separate folder.

## Exercise 1 : Normal forms

Hack Your Future is building a new website and we need your help. This is the data we want to show for each course/class.

![class data](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/abbed214-e743-484c-b14e-e03c00d25f72/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=ASIAT73L2G45KJLRNO5I%2F20191126%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20191126T103540Z&X-Amz-Expires=86400&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDgaCXVzLXdlc3QtMiJHMEUCIB52U24JY448x3BKC%2Fd5wh37Mo1f5LsiQVHmAPxcT%2FJ6AiEA179l%2B065GhQElNva%2FhIckfT9K%2By7mnNPY7EzlMlaj%2Fsq0gIIcRAAGgwyNzQ1NjcxNDkzNzAiDEaM7OYph0avCOVPAyqvAqu80g7nU4ciCF90VwLblmp%2BOwOXI28nRxbPt0NJWBqhJ1bttMp8iUuPFT%2BqVTJPSsDplli%2F%2BwJUtX8kTJjzwvXUp8%2FIFO6ROTEqlscz3mqJgsmTOmNY4mJ92XMNsyM0M%2BSh7A9XPa9DZvrIwk0u1XwNgtWBgM4%2BR5jX6yhUJAASriromSonIPYuHPxq9kUt9E0L1kXWsca0jRZPSZi3mcUUyWT3uuAqfx2A2wmkblE3DBQcYlNwq7iyynvNq4J5kPc6x5EfMpps2gOKV5y4Vep7vzFba4UyEnJo3t5Tsgup69%2BZx0o3YDxP2uTXX6CV784an2wlNPuGo6H8%2FW5MRMWiPGzChAl04o5UeYfrEVbyOkbrBA%2BE8SFYz3NH%2Fcddt10wU%2FYGGonmJXxz4uaSWzCEqvPuBTrNAhxjUuCSuTOsrGsITrGV2FpTDpNY%2BJDnqO%2FEBa%2BE%2BQfzxFAWq9iSmW5wvrGtsIlZ%2Bd6DokHnyh7GIU%2F56%2F5eanM32t%2F3RpFdeA8dl8yKHKsGOic6FvwERT8FFrQPSSpLbTjGN9QRqbET%2B5t%2B0yiqsiI5mU3ADsd%2FT50Ju3FHs6OJ3JP7oDygaoHjOm1%2B1NtDQ6LGkcqGBZgVEjGwTVvwtTmqOuHaHOGRze6UDZfbH%2Bvwi%2Fss93v8wzaQnSbuDsRBQ9kUic8vdYURfe3lbOhGnDJUT8N2T2skmSb7CvyKc52hbsR%2B4Xsi6bUS3rjP5hOlTOfLV1zfftnu%2FsSDQ3%2BHTTHjLkX7wT2%2FIMbGq4e%2FQjRwuP69N%2B1XIN6CBztkqmtzaiED8OAUPoznCpBXdtRGLbtSgHU8QWTi1Dw1%2F3Wa7XVsf07JjCD2hKapqhdFDQ%3D%3D&X-Amz-Signature=552643b86db4856e54dcd28b6e02da43b4749e01eb2f3aabd6be8cd39d1e90d5&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

The idea was to create two tables: `class(id, description, numberofstudents, startdate, teacherid, teachername, teacheremail)` and `students(id, name, grade)`.

Can you help us to normalize the database? Write a single javascript file with commands to create the tables for the database and insert the data from the example above.

## Exercise 2 : Transactions

In this exercise you will use the company database. 

It turns out that many department are adopting a flat structure. In this flat structure, there is one manager for the department and everyone reports to him. There are no middle-managers. You need to write a javascript function that access as parameters a department number and employee number `function flatify(dept_no, emp_no)`. The function then updates the database and makes this employee a manager for the department and also sets all employees in that department to report to him. Because the function uses two queries make sure to use transactions. In case of an error rollback the transaction.

## Exercise 3 : SQL injection
