# My Shop: Shashlik House

Student: Shagzada Baatyrbekova

My shop sells: All kinds of hot shashlik and grilled kebabs (beef, lamb, chicken, and lula kebab).

## 1. Backend

### What is a backend?

The backend is the hidden "brain" of a website that works on a server. Customers do not see it, but it handles all the logic, processes orders, and connects the website to the database.

### What will the backend of my shop do? (3 things)

- Register new hungry customers and check their login details.
- Calculate the total price of skewers and sauces in the shopping cart.
- Save new food orders to the database and send them to the kitchen.

### What is a request? Example from my shop.

A request is a message sent from the customer's browser to the server asking for information or an action. 
Example: When a customer clicks "Order Now" on 3 skewers of Lamb Shashlik, the browser sends a request to the backend to create a new order.

### What is a response? Example from my shop.

A response is the answer that the server sends back to the customer's browser after processing a request. 
Example: After saving the shashlik order, the backend sends a response back showing "Your shashlik is on the grill! Order confirmed." on the screen.

### A user opens my shop page. What happens? (page -> backend -> database -> backend -> page)

1. **Page:** A hungry user opens my website, and the browser sends a request to the backend to load the menu.
2. **Backend:** The backend receives the request and asks the database for all available shashlik dishes.
3. **Database:** The database finds all the dishes, prices, and meat types in the `products` table and sends them back.
4. **Backend:** The backend organizes the menu data and sends it as a response to the user's browser.
5. **Page:** The browser shows the photos, prices, and types of shashlik on the screen so the user can choose.

## 2. Database

![My database](database.png)

### What does each table store?

- **products:** Stores the menu items (ID, name of the shashlik, price, and type of meat like beef, lamb, or chicken).
- **users:** Stores customer account details (ID, customer's name, and phone number for delivery).
- **orders:** Stores every purchase, showing which customer ordered which shashlik and how many skewers they bought.

### What is a primary key? Example from my tables.

A primary key is a unique ID number given to every row in a table so no two items or orders ever get confused. 
Example: In my `products` table, `id` is the primary key—so "Lamb Shashlik" has `id: 1`, and "Chicken Wings" has `id: 2`.

### How does the table orders connect users and products?

The `orders` table uses foreign keys (`user_id` and `product_id`) that link directly to the primary keys (`id`) in the `users` and `products` tables. This connects a specific customer to the exact shashlik they ordered without duplicating all their personal info every time.
