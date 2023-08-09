# 1. Introduction
### 1.2 Scope
PriceByte is a web application that will use natural language processing (NLP), comparisons and filters, among other functions, to allow users to search for products by name directly or based on a description given through text. The web application will allow users to search for a specific product or enter a description of the product they are looking for. This description will be processed with NLP to understand the customer's intent and generate the corresponding search.

PriceByte will then search the catalog of technology products registered on the platform and present relevant product information matching the name or description provided. In addition, the application will offer the ability to compare different products, allowing customers to make informed decisions based on features, prices and other relevant criteria. In addition to the above, PriceByte will allow sellers to publish their products for customers to find.

PriceByte will streamline the process of finding technology products for users. It aims to save time and effort by providing an efficient way to find products in a catalog with a wide variety of products on the web without having to search or inquire about the value and quality of the product at multiple locations in one place. In addition, it also highlights the reach that the web application will give to the stores or sellers of such products.
The above statement is consistent with similar statements in higher level specifications, such as the system requirements specification, modeling, etc. Where the functionality of the product and its algorithm to compare different types of technology products on the platform is further established, ensuring security and a pleasant experience for the parties involved.

### 1.3 Product Overview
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

# 3. Specific requirements
### 3.2. Functions
1. If a client wants to find a product, then the system shall help him/her by means of filters and AI.
2. The system shall provide the client with the ability to compare products.
3. The system shall have a review section.
4. If a seller wants to be part of the platform, then the system shall register him/her or log in.
5. If a client wants to make a comment or save products, then the system shall register him/her or log in previously.
6. The system shall allow sellers to manage their products with operations CRUD.
7. The system shall store information about products, reviews, seller acounts and client accounts in a database.
8. The system should generate statistical reports on the technology product for the seller.
9. The system should have descriptions and opinions of each product.
10. The system should make recommendations based on user searches.
11. The system should report users and comments who behave inappropriately.
12. The system should include a section for “Favorite products”.
13. if the user wishes to change the theme of the page, then the system should provide a feature to customize appearance.
14. The system could have a section of discounts and offers.
15. if a user wants to remind a viewed product, then the system could have a user´s search history.
16. The system could make custom notifications.
17. The system could offer a price tracking function.
18. The system could have a trend tracking system to all users.
19. The system could have information about the availability of a product.
20. The system could have a calendar of “comming out features”.

### 3.6. Design constraints
- The system must be a web application developed in HTML, CSS, JS, Python and Django.
- The system must incorporate the use of inheritance between templates provided by Django, to avoid code repetition and make the web application more optimal.
- The system must make use of Django generic classes if necessary in CRUD processes, thus, giving organization to the code and using the optimized tools provided by the framework.
- The system must make use only and exclusively of the Django ORM for processes related to the structuring of the database.
- The system must respect the model - view - template structuring provided by the framework.
- The system data must be kept updated and organized in their respective branches in the remote repository (GitHub) to allow collaborative work in an optimal way.
- The system must have data analysis to provide information to the web application itself.
