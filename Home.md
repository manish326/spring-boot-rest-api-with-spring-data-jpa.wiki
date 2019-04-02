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

**JpaRepository**

Spring Data JPA provide the interface JpaRepository.

Exposes methods (Some by inheritance from parents)

findAll()

findById(...)

save(...)

deleteById(...)

others

**Development Process**

1. Extends JpaRepository interface
2. Use your repository in app
3. No need to write implementation class

**Step1: Extend JpaRepository interface**

`public interface EmployeeRepository extends JpaRepository <Employee, Integer>{`
`//No implementation code`
`}`

**Step2: Use Repository in your code**

       `@Service`
       `public class EmployeeServiceImpl implements EmployeeService {`

	`private EmployeeRepository employeeRepository;`
	
	`@Autowired`
	`public EmployeeServiceImpl(EmployeeRepository theEmployeeRepository) {`
		`employeeRepository = theEmployeeRepository;`
	`}`
	
	`@Override`
	`public List<Employee> findAll() {`
		`return employeeRepository.findAll();`
	`}`
       `}`

