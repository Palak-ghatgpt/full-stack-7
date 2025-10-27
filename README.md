<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Express + React with Axios — Product List Example</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      line-height: 1.6;
    }
    h1, h2 {
      color: #333;
    }
    pre.code {
      background-color: #f4f4f4;
      border: 1px solid #ccc;
      padding: 10px;
      overflow-x: auto;
    }
    code {
      font-family: Consolas, monospace;
      background-color: #eef;
      padding: 2px 4px;
      border-radius: 4px;
    }
  </style>
</head>
<body>

  <h1>Express API & React Frontend Integration using Axios</h1>
  <p><strong>Objective:</strong> Create a simple Express backend API that returns a list of products, and a React frontend that fetches these products via Axios and displays them, including loading states and error handling.</p>

  <h2>1. Backend Setup (Express API)</h2>
  <pre class="code"><code>
// server.js

const express = require('express');
const cors = require('cors');

const app = express();
const PORT = process.env.PORT || 5000;

app.use(cors());                  // allow cross-origin requests from React frontend
app.use(express.json());

// Sample products data
const products = [
  { id: 1, name: 'Product A', price: 100 },
  { id: 2, name: 'Product B', price: 200 },
  { id: 3, name: 'Product C', price: 300 }
];

// API route to get products
app.get('/api/products', (req, res) => {
  res.json(products);
});

// start server
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
  </code></pre>
  <p>**Notes:** Use `npm init -y` then `npm install express cors`. The endpoint is `/api/products` returning JSON. The frontend will fetch from this endpoint.</p>

  <h2>2. Frontend Setup (React + Axios)</h2>
  <pre class="code"><code>
// In the React project (created via npx create-react-app)

// App.js

import React, { useEffect, useState } from 'react';
import axios from 'axios';

function App() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading]   = useState(true);
  const [error, setError]       = useState(null);

  useEffect(() => {
    const fetchProducts = async () => {
      try {
        const response = await axios.get('http://localhost:5000/api/products');
        setProducts(response.data);
      } catch (err) {
        setError('Error fetching products');
        console.error(err);
      } finally {
        setLoading(false);
      }
    };

    fetchProducts();
  }, []);

  if (loading) {
    return <div>Loading products…</div>;
  }

  if (error) {
    return <div>{ error }</div>;
  }

  return (
    <div>
      <h1>Product List</h1>
      <ul>
        { products.map(p =>
          <li key={p.id}>
            {p.name} — ₹{p.price}
          </li>
        ) }
      </ul>
    </div>
  );
}

export default App;
  </code></pre>
  <p>**Notes:** Install Axios via `npm install axios`. Make sure the backend URL matches your server (here `http://localhost:5000/api/products`). Handles loading, error, and data states.</p>

  <h2>3. How to Test</h2>
  <ul>
    <li>Start the backend: `node server.js` (or `nodemon server.js`). Ensure it runs on port 5000.</li>
    <li>Start the React frontend: `npm start` inside the React project directory. It will typically open on `http://localhost:3000`.</li>
    <li>You should see the “Product List” displayed with the name and price of each product fetched from the backend.</li>
    <li>To test error handling, you can stop the backend server and reload the frontend to see the error message.</li>
  </ul>

  <h2>4. Additional Tips</h2>
  <p>Some additional considerations and enhancements:</p>
  <ul>
    <li>You may set up a `"proxy": "http://localhost:5000"` in your React project’s `package.json` so you can use relative URLs like `/api/products` instead of full URL. This helps avoid CORS/header issues. (See article on connecting React & Express) :contentReference[oaicite:0]{index=0}</li>
    <li>Ensure CORS is enabled in the backend via `cors()` so the frontend on a different port can access the API. The Express “cors” middleware helps with this. </li>
    <li>Use Axios features like interceptors or a common HTTP service layer for larger apps. :contentReference[oaicite:1]{index=1}</li>
    <li>Make sure to handle loading states and errors (as we did) so that the UI is user-friendly.</li>
    <li>For real apps: use environment variables, secure APIs, authentication, route separation, etc.</li>
  </ul>

</body>
</html>
