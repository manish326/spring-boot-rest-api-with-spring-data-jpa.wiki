# Spring Data JPA

**The Problem**

We saw how to create DAO for Employee. 

We created EmployeeDAO interface and EmployeeDAOImpl implementation class.

What if we need to create DAO for another entity or tons of entity. (Customer, Student, Product, Books ....).

We have to repete all the code again.

**Creating DAO**

`@Override`
`public Employee findById(int theId) {`

   `Employee employee = entityManager.find(Employee.class, theId);`

   `return employee;`
		
`}`

Most of the code is same. Only difference is entity type and primary key.

**Solution:**

Create a DAO on the fly, which plug-in entity type and primary key and provide basic CRUD operations.

Spring Data JPA is the solution!!!

Help to minimize poiler-plate DAO code.