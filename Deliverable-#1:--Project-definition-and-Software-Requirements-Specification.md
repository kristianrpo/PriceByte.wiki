# 1. Introduction

### 1.1 Purpose
The purpose of the software is to improve, make it easier and more efficient to search for products in a web page

### 1.2 Scope
PriceByte is a web application that will use natural language processing (NLP), comparisons and filters, among other functions, to allow users to search for products by name directly or based on a description given through text. The web application will allow users to search for a specific product or enter a description of the product they are looking for. This description will be processed with NLP to understand the customer's intent and generate the corresponding search.

PriceByte will then search the catalog of technology products registered on the platform and present relevant product information matching the name or description provided. In addition, the application will offer the ability to compare different products, allowing customers to make informed decisions based on features, prices and other relevant criteria. In addition to the above, PriceByte will allow sellers to publish their products for customers to find.

PriceByte will streamline the process of finding technology products for users. It aims to save time and effort by providing an efficient way to find products in a catalog with a wide variety of products on the web without having to search or inquire about the value and quality of the product at multiple locations in one place. In addition, it also highlights the reach that the web application will give to the stores or sellers of such products.
The above statement is consistent with similar statements in higher level specifications, such as the system requirements specification, modeling, etc. Where the functionality of the product and its algorithm to compare different types of technology products on the platform is further established, ensuring security and a pleasant experience for the parties involved.

### 1.3 Product Overview

#### 1.3.1 Product Perspective
The product, which is a price comparison and product recommendation system for a specific mall, interacts within a larger system that includes both the digital environment and the physical mall infrastructure. The primary goal of this product is to provide users with the ability to compare prices of different products within the mall, apply filters to search for specific items, and receive personalized recommendations based on their preferences.

- **System Interfaces:**
The product interfaces with the mall's database, which stores information about various products, their prices, locations within the mall, and other relevant details. It also interfaces with external data sources, possibly to retrieve updated product information and prices. Additionally, the product might integrate with the mall's inventory management system to ensure accurate real-time data.

- **User Interfaces:**
The user interface involves a web or mobile application that users interact with. This interface enables users to input their search criteria, view price comparisons, apply filters, and receive recommendations. The user interface should be intuitive, responsive, and user-friendly, catering to a diverse range of users.

- **Hardware Interfaces:**
The product relies on hardware components such as servers to host the application, databases to store information, and possibly IoT devices within the mall to track user locations or gather real-time inventory data.

- **Software Interfaces:**
The product interacts with various software components, including the mall's database management system, data retrieval services, and any external APIs used for gathering product information or comparing prices.

- **Communications Interfaces:**
The product communicates with the mall's network infrastructure to access the central database and other external data sources. It might also use APIs to communicate with third-party systems for additional data or services.

- **Memory:**
The system needs memory resources to store user preferences, search history, and product details. This data can be stored temporarily in volatile memory or in more persistent storage such as databases.

- **Operations:**
The software performs operations such as searching for products, comparing prices, processing filters, and generating recommendations. It should handle these operations efficiently to provide a seamless user experience.

- **Site Adaptation Requirements:**
Depending on the specific mall's layout and infrastructure, the software might need to be adapted to handle different store arrangements, physical layouts, and the potential inclusion of new stores or product categories. The software should be flexible enough to adapt to changes within the mall environment.

#### 1.3.2 Functions
The web application has several main functionalities, each of which enhances the experience of the customer and the seller, generating the expected product. These functionalities are accompanied by certain conditions and limitations. The main functionalities are detailed below:
- **Natural Language Processing (NLP)**: PriceByte uses advanced NLP algorithms to interpret user input, allowing them to search for products with a product description, this capability allows for an easier and more intuitive product search experience.
- **Product search by name or description**: Customers can search for products directly by typing the product name or providing a description of the desired item.
- **Catalog search**: PriceByte accesses a database (catalog) of technology products registered in the platform and performs the corresponding CRUD operations. Ensuring a wide variety of technology products are available for users to explore.
- **Product Comparison**: The web application allows customers to compare different products based on various attributes, such as features, prices, reviews, etc. This feature enables informed product selection decisions.
- **Filters**: PriceByte offers the ability to apply filters based on specific criteria, such as price ranges, brand, ratings, etc. This functionality helps customers refine their search results according to their preferences.
- **Registration and login for customers and sellers**: PriceByte allows customers to have an account on the web application to give feedback to people about the quality of certain products and so on in the review system, in addition to being able to store the product searches that he/she performs. On the other hand, the seller of the product can give a greater scope to what he sells and also check the quality of their products and the number of people who have reviewed them.

In terms of capabilities, we have to:
- The web application must have scalable capabilities to handle the increase in search requests, as well as the increase in sellers registering products on the platform, while maintaining a seamless user experience.
- The web application must have the ability to adapt to different mobile devices without losing essential content.
- The web application must have strong security measures in place to protect user data and ensure the privacy of sensitive information during searches and comparisons.

And as for restrictions/limitations: 
- The performance of the web application depends on the continuous update in the database on the information it contains (product availability).
- The performance of natural language processing in the web application depends on the quality of the text provided by the client.
- The web application is limited only to providing information on the products registered in the application, not external to them.
- The web application does not assume responsibility for possible problems in the purchase process or the quality of the product, as it only provides useful information and the responsibility lies with the seller.

#### 1.3.3 User Characteristics

The main characteristic of our users is being consumers, this covers several ranges of ages, mainly teens and adults with an medium-hight educational level, this based in the purchasing power and the needing to buy online, our users have an intermediate-high experience buying online but mostly with no technical knowledge about shopping and web. Our user profile is a  common person (teen/adult) looking for a product (Specific or just searching what to buy), it can be frequently or once in a while.

#### 1.3.4 Limitations

Some limitations we have encountered are: 

- Product labeling: To the correct performance of the model, the products need to be labeled with several categories to more accuracy in the results and this manual labeling can be a limitation
- The Performance of the model: Talking about the model is necessary to consider limitations like:
    - The computing capacity
    - Limited interaction between the input and the model
    - Appropriate training of the model
    - Processing inputs: The model has to interpret different types of writings, errors, explanations etc, we are considering that the model assumes be able to understand various types of products explanations
- Lack of product information: No enough information given by the owner in the product description, images uploaded, uses and prices
- Compatibility with devices and browsers
- Constant internet connection

### 1.4. Definitions:
**Abbreviations and acronyms:**

API stands for application programming interface.

Internet of Things (IoT)

Software Requirements Specification (SRS)



**Technology Ideas:**

1. **Application Programming Interface (API):** An assortment of protocols, procedures, and instruments that permit communication between various software programs. In the project's environment, APIs might be used to get recommendations from other sources, compare costs, and access product information.



2. **Filter:** A set of standards used to whittle down product listings or search results based on user preferences. Users can utilize filters to focus their product search on characteristics like brand, category, price range, and more.



3. **Hardware Interfaces:** The connections and exchanges that take place between a software program and the actual hardware parts. Hardware interfaces in this project may include connections
4. Internet of Things (IoT): A network of linked physical objects that are equipped with sensors and software to share data. IoT devices at the mall could offer real-time information on product availability and location in the context of the project.



5. **Price comparison:** The process of examining the costs of the same item at other mall retailers. This comparison is made easier by the software application, which also shows the user the results.



A customised proposal sent to users based on their interests, search history, and browsing habits is called a "product recommendation." The system creates recommendations based on the user's interests using algorithms.



6. **Search Criteria:** The user-provided criteria and phrases used to start a search for particular products. The

7. **Software Interfaces:** The connections and exchanges that take place between various software parts of the system. Software interfaces in the project make it possible for the user interface, database, external data sources, and APIs to communicate with one another.

8. **User Interface (UI):** The visual interface and buttons that let users interact with software programs. Users can enter search criteria, check pricing comparisons, use filters, and get suggestions through the project's user interface.


**Actors:**
1. **Seller:** A seller is a person or entity that represents a store by managing products along with their descriptions, and they also see reviews and comments related to those products.

2. **User:** A user is an individual with the ability to interact with a system or platform, seeking out and refining their search for a range of products. This interaction is facilitated through the provision of a comprehensive and detailed description, either expressed in natural language or specified using particular terms. Moreover, users have the capability to access additional information such as references and comments associated with the products they are exploring. 

3. **Product:** A product is an item that can be searched for and posted within a store, possessing specific characteristics. It's possible for the same product to appear in different locations with varying attributes.

4. **Administrator:** An administrator is an individual responsible for overseeing and managing a platform. They have the authority to approve new sellers, monitor product comments, and ensure the platform's integrity. Administrators can remove negative comments and problematic products, safeguarding a secure and reputable environment for users.

5. **Commentary:** A commentary is an object in which customers share their opinions about products and their attributes within a store. These comments include customer information, the time of submission, and details about product delivery. Comments hold significance as they provide a preview review of a store's products for other users to see.

# 2. References
The use of technology to perform actions related to the purchase of products has had a significant evolution throughout history. From the basic catalog of more than 500 years ago to the brochure of 250 years ago, and after years of progress and new inventions, a historical event, contemporary to the present time, produced significant changes in people's purchasing habits: The pandemic. The growth of e-commerce operations and the use of these tools to obtain products grew (in Colombia), by 73% after this event, thus generating to businesses the opportunity to enrich the online shopping experience and attract consumers thanks to the reach achieved by this "trend" which, for 84% of consumers in Colombia, if the online catalog gives a good user experience, they are sure to return to the page, and therefore, get a greater reach (PYM, [Crecimiento contundente del comercio electrónico en Colombia](https://www.revistapym.com.co/articulos/consumidor/62641/crecimiento-contundente-del-comercio-electronico-en-colombia), Date access: 12/08/2023). PriceByte is a web application that benefits from the aforementioned growth, and seeks to contribute to it, not functioning purely as an online store, but as a tool that facilitates the process of purchasing technology products.

PriceByte addresses a number of key problems that users face when searching for technology products in a specific environment. These problems that the software aims to solve are:

1. **Difficulty locating products in a large catalog**: In a specific environment, e.g., a technology mall with several stores and a wide range of products, shoppers often have difficulty finding specific products that fit their needs. PriceByte solves this problem by providing users with a centralized platform where they can browse and search for technology products from that specific location. This greatly simplifies the search process and reduces the time users spend searching multiple stores. 

2. **Lack of effective comparison**: When comparing products across different physical stores, it can be complicated to gather detailed information and make meaningful comparisons. PriceByte solves this problem by allowing users to easily compare similar technology products from multiple stores in one place. PriceByte's comparison functionality allows users to evaluate differences in terms of features, pricing and other key factors, making it easier to make informed decisions.

3. **Disinformation and Lack of Details**: Customers often face a lack of detailed information about the products they wish to purchase in a physical store. PriceByte addresses this problem by providing complete and accurate product descriptions, along with relevant images and technical details. This helps users make more informed purchasing decisions and reduces the risk of buying unsuitable products.

4. **Time-to-Purchase Optimization**: In a physical shopping environment, users can spend a lot of time scrolling through different stores looking for specific products. PriceByte optimizes this process by allowing users to quickly search and find the exact location of technology products. This saves users time and energy by providing a more efficient shopping experience.

5. **Vendor reach**: There are vendors that have good products, but they are in a location that is not very crowded in a specific environment compared to other vendors in that same location, so even though the vendor has really good products, people don't realize it, and buy items of lesser quality or at prices that are not appropriate. PriceByte gives a better view of technology products to all those sellers with terms to compete in the market.

To ensure that PriceByte is a socially required product that helps solve the problems mentioned above, a survey of 129 people representing various social groups was conducted, from which it was determined that PriceByte is a feasible product and that it facilitates the search for technology products in a specific environment for 96.1% of those surveyed (for more data on the survey, see the task page in the [Information analysis section](https://github.com/kristianrpo/PriceByte/wiki/Tasks#information-analysis)).

PriceByte offers a solution that respects the privacy of users' personal data stored in the database. Also, on the code side, the SSH key method is used to connect to the remote repository, and access the critical repository data, in a more secure way than traditional HTTPS.

# 3. Specific requirements

### 3.1 External interface

The software does not have external interfaces

### 3.2. Functions
RF01. If a client wants to find a product, then the system shall provide the client with the ability to search products giving a natural language description of the product.


RF02. If a client wants to list the products by filter, then the system shall provide the client with the ability to select a filter parameter like price, rating, guarantee, and the average of the above.


RF03. The system shall organize and display the searched product by the selected filter.


RF04. The system shall display the details of each product, listing important information about the product, such as name, price, description, stock and seller data associated with the product.


RF05. If a client is logged in and is in the details of a specific product, then the system shall allow the user to view the reviews section of that product, where other clients’ comments and rates are listed.


RF06. If a client is logged into the platform, then the system shall provide the client with the ability to leave comments and rate products.


RF07. If a seller wants to be part of the platform, then the system shall provide the seller with the ability to register on the platform, requesting the name of the company, NIT, email, password, address, cellphone, and stall number.


RF08. If a client wants to be part of the platform, then the system shall provide the client with the ability to register on the platform, requesting the username, email and password.


RF09. The system shall provide the seller and the client with the ability to login to the platform, requesting an email and password.


RF10. If a seller is logged in, then the system shall allow sellers to create products (requesting ID, name, category, description, supplier), edit all fields of a product, and delete products.


RF11. The system shall store information about products, reviews, seller accounts, and client accounts in a database.


RF12. If the seller is logged in, then the system should generate statistical reports about the best-rated products of each seller.


RF13. If the client is logged in and wants to mark a product as a favorite, then the system should include the product in the "Favorite products" section of the client.


RF14. If the client is logged in, then the system should make product recommendations based on each client's favorite products.


RF15. If the seller is logged in and considers a comment inappropriate, then the system should provide the seller with the ability to report the comment.


RF16. If the user wishes to change the theme of the page, then the system should provide a feature to customize the appearance.


RF17. The system could provide the client with the ability to search and find discounts and offers for products.


RF18. If a client is logged in, then the system could offer him the possibility to search his product history for previous searches.


RF19. The system could provide the client with custom notifications via email about discounts and offers for products.


RF20. If the client is logged in, then the system could provide him/her with a price tracking system for a specific product.




### 3.3. Usability Requirements

RU01. **Effectiveness Requirement:**
   The software system must ensure that at least 90% of users can successfully complete a product search and price comparison within two minutes of initiating a search, across different product categories and filters. <br/>

RU02. **Efficiency Requirement:**
   The software system should allow users to apply and adjust filters intuitively. Users should be able to modify filter settings and reapply them without more than five interactions (clicks or taps) on average. <br/>

RU03. **Satisfaction Requirement:**
   User satisfaction surveys should consistently yield a score of at least 4.2 out of 5 in terms of ease of use, visual appeal, and overall satisfaction with the system's recommendation accuracy. <br/>

RU04. **Contextual Adaptability Requirement:**
 The system should ensure optimal readability and usability on various screen sizes and resolutions. <br/>

RU05. **Error Handling and Recovery Requirement:**
   The software should provide clear and informative error messages whenever a user enters incorrect search criteria or experiences a connectivity issue. The error messages should guide users on how to correct the issue and continue using the system seamlessly. <br/>


RU06. **Response Time Requirement:**
   The software system should ensure that 90% of search queries and actions, such as applying filters or viewing recommendations, are responded to within 3 seconds of user interaction. <br/>

RU07. **Navigation and Orientation Requirement:**
    Users should be able to easily navigate back to previous screens or steps within the application using a consistent and intuitive navigation structure, reducing the risk of user disorientation. <br/>

### 3.4. Performance Requirements


RP01. **Simultaneous User Support Requirement:** 
   The software system should accommodate at least 50 simultaneous users interacting with the system at any given time. <br/>

RP02. **Data Handling Requirement:**
   The software system must handle a diverse range of product information, including text, images, and pricing data. It should support a minimum of 1,000 distinct product listings. <br/>


RP03. **Transaction Processing Requirement:**
   The system must handle a minimum of 100 search queries, product comparisons per minute during normal workload conditions. <br/>


RP04. **Peak User Load Requirement:**
   The system should be designed to handle a surge in user activity during promotional events, aiming to accommodate a 50% increase in simultaneous users compared to regular usage patterns. <br/>

RP05. **Data Synchronization Requirement:**
When fetching real-time data from IoT devices within the mall, the system should update product availability and location information within 2 minutes of the change occurring. <br/>

### 3.5 Logical Database requirements

Types of information: 

- Seller’s information (Name of the company, email, Password, Phone number, address, local number, DNI)
- User information (Name, last name, birthdate, email, password)
- Admin Information (Name, email, password)
- Comments information (title, Author, date, rating, description)
- Product Information (Product name, image, categories, description, distributed by, price, Quantity, code)

Frequency of use:

- Seller’s information → it will be used each time the seller authenticates
- User information → it will be used each time the user authenticates
- Product Information → Its going to be used to show products in the user interface
- Comment information → Its going to be used each time you open a product
- Admin information → it will be used each time the admin authenticates

Accessing capabilities: 

- Seller’s information → Its available for the seller to edit and for the administrator to see
- User information → Its available to the user to edit anytime and for the administrator to see
- Admin information → Its available for the admin to edit
- Comment information → Its available for the user to see, admin to manage
- Product Information → Its available for the seller and the administrator to edit and for the users is available to edit only the comments

Data entities and relationships:

- Relation between product and categories → a product belongs to 1 or more categories
- Relation between Users and comments → a user is able to leave 1 comment
- Relation between Products and comments → A product can have 0 or more comments
- Relationship between product and company → Through “Distributed by” is going to be a relation between that product and a company name, 1 or more products belong to 1 company

Integrity Constraints: 

- ‘email’ needs to be with a domain
- ‘Price’ Can’t be negative values
- ‘Quantity’ Can’t be Negative values
- ‘Categories’ Must be predefined
- ‘Seller’s code’ Needs to be digits and text
- ‘Password’ Has to be unique and combination of letters and numbers

Data retention requirements 

- Products with offensive comments, the comment will be deleted
- Sellers with more than a year without any activity will be erased from the database
- Data of a discontinued product will be erases from the database



### 3.6. Design constraints
- The system must be a web application developed in HTML, CSS, JS, Python and Django.
- The system must incorporate the use of inheritance between templates provided by Django, to avoid code repetition and make the web application more optimal.
- The system must make use of Django generic classes if necessary in CRUD processes, thus, giving organization to the code and using the optimized tools provided by the framework.
- The system must make use only and exclusively of the Django ORM for processes related to the structuring of the database.
- The system must respect the model - view - template structuring provided by the framework.
- The system data must be kept updated and organized in their respective branches in the remote repository (GitHub) to allow collaborative work in an optimal way.
- The system must have data analysis to provide information to the web application itself.
- The system must have high quality images of the products, taken from different angles.
- The system must have a uniform size and style for product images for an organized appearance.
- The system as a whole must have a consistent visual style, using the established color palette, fonts and styles of elements such as buttons and links.
- The system must maintain the same design structure on all pages so that users feel familiar.
- The system must have fonts that are readable for both computers and mobile devices.
- The system must have a responsive design.

# 4. Video
[PriceByte VIDEO](https://vimeo.com/855227744)