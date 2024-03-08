# Welcome to Group 4 Thneed Inc. Phase 1

## Our Project
Our Thneed order system is designed for an employee of the thneed company to keep track of orders in the system. It Stores all of the orders and customer information in a text file to be read and edited by the program. The program has the functionality to add a customer, add a new order, and view the order information.

## Architecture
- **Character Class**: The character constructer includes several important elements: customerId, name, address, phone, previousOrders, and currentOrders. It also has all of he necessary get and set methods for each element in the class. It also has a toString method that we never got to implement its functionality on the main page.
- **Order Class**: The order class contains the information for storing the order information: Order Number, customer, date ordered, date filled, and the thneeds array list that stores the details of the thneeds tied to the order. It also has all of the necessary get and set methods to call and update the orders and thneed information.
- **Thneed Order class**: The Thneed Order class contains the order quantity, size and color as well as the get and set methods. The theed order class is stored along side its order in the text file.
- **FileIO class**: This class is responsible for all operations with the text file. It has the loadCustomer(), loadOrders(), saveCustomer(), and saveOrders(). In order these functions load the customers from the test file, loads the orders from the text file, save the new customers to the text file, and saves the new orders to the test file. It also has the helper functions formatDate(), parseDate(), and findCustomerId(). Format date uses the SimpleDateFormat to ensure all dates are properly formatted and match. Parse date takes in a date string and formats it as a date.
- **ThneedMainWindowController**: This is the main page for the program. It contains all the buttons and fields needed for the program. The main methods it has are initialize(), newOrderClick(), newCustomerClick(), and editDateClick(). These have the following functionality in order, to load the orders and listen to event clicks when the program is run, add a new order via a pop up window, add a new customer via a pop up window, and edit the date of the selected order via a pop up window. It also has the helper functions loadOrderOutput(), and formatDate(). These load the orders from the text file and display them on the main page and format the date objects so they can properly be handled. 
- **ThneedNewOrderWindowController**: This controller is a pop up when a button on the main window is clicked. It has the functionality to save new orders to the text file. It has the initialize() to load the current date when the window is opened. it has the cancelOrderButtonClick() to clear the order information from the fields, and it has the submitOrderButtonClick() to add an order and write it to the text file.

- **ThneedNewCustomerWindowController**: this controller has the function customerSubmitButtonClick() that submits a new customer to the text file. The customerCancelButtonClick() function clears the fields in the pop up window.

- **ThneedEditDateWindowController**: this was supposed to load a pop up and display the information of the selected order with the ability to update/edit the filled order date. (Not working)

- **ThneedViewCustomerWindowController**: This was supposed to load a pop up window that displayed the customer information from the selected order on the main page. (Not working)
#### Architecture Diagram
![Architecture Diagram](https://github.com/leyla-gulsen/I311_project_part1/blob/master/images/architecture_diagram.png)

## Unresolved Bugs/Issues
* Edit date (no functionality)
* Save button (no functionality)
* view customer (no functionality)
* If a customer is added after orders, the load orders wont work. text file structure must be: all customers: then all orders
* When an order on the main page is selected, only the order information is passed to the text field to display the selected order.
### JUnit 5 (Jupiter)
* Leyla created the JUnit test files on her local computer where JUnit 5 was available. The tests only work with JUnit 5.
* CustomerTest.java passes
* OrderTest.java passes
* FileIOTest.java does not pass due to FileIO.java being incomplete
* Customer and Order test files only pass and work when the boundaries in Customer and Order are enabled (not commented out). BUT the functionality of our project does not work when boundaries are enabled for now. 
- **CustomerTest.java** passing all tests ![CustomerTest.java passing all tests](https://github.com/leyla-gulsen/I311_project_part1/blob/master/images/customertest.png)
- **OrderTest.java** passing all tests ![OrderTest.java passing all tests](https://github.com/leyla-gulsen/I311_project_part1/blob/master/images/ordertest.png)

## Road Map
1. Assigned roles and classes to each person, Created repository, Added instructors and teammates to repository. 
2. Start work on GUI, Start setup of file structures, Created branches. 
3. Created design for GUI on SceneBuilder, got customer and order classes created. 
4. Continue to work on individual classes and methods, Exam retake, not much productivity today. 
5. Ensure that the GUI is working with java project, FileIO class made. 
6. Began work on handlers, all three classes had changes made to them, additional thneedOrders class was made to store thneed data. 
7. Finished working on making new customers, changes to FileIO class.
8. Finished working on making new orders and saving to file.
9. Finished working on reading textfile and loading the data into the program in the required places. Major issues with the loadOrders function but it is functional. 
10. Phase 1 due, Make sure code is commented and running properly. 
