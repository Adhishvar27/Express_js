# Express.js Practice

My exercises while learning Express, building up from a single middleware to small REST APIs organised into routers, controllers and services.

## Highlights

**[E-commerce API with error handling](Task_10_ecommerce_prj_2_with_error_handling)** is the most complete one. It covers users, products and carts, and has:

- separate routers, controllers and a service layer
- a custom `AppError` class that carries a status code
- an async wrapper that passes errors to one central error handler
- validation for missing fields, duplicate IDs and unknown products

**[Student and course portal](Task_9_And_Project)** is a small API with separate student and course routers and 404 handling.

## All exercises

| Exercise | Topic |
| --- | --- |
| `task1.js`, `task2.js` | Middleware basics |
| `task3_1.js`, `task4.js` | GET and POST routes, JSON bodies, 404 page |
| `task5.js` | Route and query parameters |
| `task6.js` | Request logging middleware |
| `Task_7` | Splitting routes with `express.Router` |
| `task 8` | Books API with routers and a data module |
| `Task_9_And_Project` | Student and course portal |
| `task_10_E_commerce_prj` | E-commerce API with controllers |
| `Task_10_ecommerce_prj_2_with_error_handling` | The same API with a service layer and central error handling |
| `task_11`, `task_12` | Serving HTML from a controller |
| `task_13` | HTML form that posts to the API with Axios |

Data is kept in memory, so it resets when the server restarts.

## Run an exercise

You need Node.js 18+.

```bash
git clone https://github.com/Adhishvar27/Express_js.git
cd Express_js
npm install express
cd Task_10_ecommerce_prj_2_with_error_handling
node task10.js
```

Most exercises run on http://localhost:3000. `task2.js` uses port 3200, and `task4.js`, `task5.js` and `task6.js` use port 4000.

For example, with the e-commerce API running:

```bash
curl http://localhost:3000/products
curl http://localhost:3000/cart/1
```
