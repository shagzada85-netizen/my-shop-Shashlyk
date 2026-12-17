# My Shop: Shashlik Master

Student: Shagzada Baatyrbekova

My shop sells: Different kinds of shashlik and grilled meat (beef, lamb, chicken, and lula kebab).

## 1. Backend

### What is a backend?

Backend is the hidden part of the website that works on a server. Users cant see it, checks data and connects the site to the database.

### What will the backend of my shop do? (3 things)

- Create accounts for new customers and check passwords.
- Count the total price of shashlik skewers in the order.
- Save new orders to the database so cooks can see them.

### What is a request? Example from my shop.

A request is when the browser asks the server to do something or give some info.
Example: A user clicks "Order" on 4 skewers of beef shashlik, and the browser sends a request to the backend to make this order.

### What is a response? Example from my shop.

A response is the answer from the server back to the user's screen.
Example: After saving the order, the backend sends a response and the user sees "Order accepted, wait 20 minutes" on the page.

### A user opens my shop page. What happens? (page -> backend -> database -> backend -> page)

1. Page: The user opens my website and the browser sends a request to show the shashlik menu.
2. Backend: The backend gets this request and asks the database for the list of products.
3. Database: The database finds all shashlik names, prices and meat types in the products table and gives them to the backend.
4. Backend: The backend packs this info and sends it back as a response to the browser.
5. Page: The user sees the menu with prices and meat types on their screen.

## 2. Database
![My database](https://githubusercontent.com)
### What does each table store?

- products: keeps info about the food (id, name of shashlik, price, and what meat it is).
- users: keeps info about clients (id, user name, and phone number).
- orders: keeps all orders, shows who bought what shashlik and how many skewers.

### What is a primary key? Example from my tables.

A primary key is a special unique number for every row in a table so they dont mix up.
Example: In my products table, id is the primary key. Lamb shashlik has id 1, chicken shashlik has id 2, and they cant have the same id.

### How does the table orders connect users and products?

The orders table has user_id and product_id columns. They work as links (arrows) to the id in users and products tables. So instead of writing the user's name and phone again in every order, we just put their id number.
