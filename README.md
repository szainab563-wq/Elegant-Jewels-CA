# Elegant-Jewels-CA
// Secure E-commerce Website (React + Firebase + Stripe) // Instructions: // 1. Create a Firebase project and Firestore database. // 2. Add your product images & prices in Firestore collection 'products'. // 3. Replace Stripe API keys with your own. // 4. Deploy to Vercel or Firebase Hosting.

// ========================== // src/firebase.js import { initializeApp } from 'firebase/app'; import { getFirestore } from 'firebase/firestore';

const firebaseConfig = { apiKey: "YOUR_FIREBASE_API_KEY", authDomain: "YOUR_FIREBASE_PROJECT.firebaseapp.com", projectId: "YOUR_FIREBASE_PROJECT", storageBucket: "YOUR_FIREBASE_PROJECT.appspot.com", messagingSenderId: "YOUR_SENDER_ID", appId: "YOUR_APP_ID" };

const app = initializeApp(firebaseConfig); export const db = getFirestore(app);

// ========================== // src/App.js import React, { useEffect, useState } from 'react'; import { collection, getDocs } from 'firebase/firestore'; import { db } from './firebase'; import Cart from './Cart'; import Checkout from './Checkout';

function App() { const [products, setProducts] = useState([]); const [cart, setCart] = useState([]);

useEffect(() => { const fetchProducts = async () => { const querySnapshot = await getDocs(collection(db, "products")); setProducts(querySnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))); }; fetchProducts(); }, []);

const addToCart = (product) => { setCart([...cart, product]); };

return ( <div> <h1>My Shop</h1> <div style={{ display: 'flex', flexWrap: 'wrap' }}> {products.map(product => ( <div key={product.id} style={{ margin: '10px', border: '1px solid #ccc', padding: '10px' }}> <img src={product.image} alt={product.name} style={{ width: '150px', height: '150px' }} /> <h3>{product.name}</h3> <p>${product.price}</p> <button onClick={() => addToCart(product)}>Add to Cart</button> </div> ))} </div> <Cart cart={cart} setCart={setCart} /> <Checkout cart={cart} setCart={setCart} /> </div> ); }

export default App;

// ========================== // src/Cart.js import React from 'react';

function Cart({ cart, setCart }) { const removeItem = (id) => { setCart(cart.filter(item => item.id !== id)); };

const total = cart.reduce((sum, item) => sum + item.price, 0);

return ( <div> <h2>Cart</h2> {cart.map(item => ( <div key={item.id}> {item.name} - ${item.price} <button onClick={() => removeItem(item.id)}>Remove</button> </div> ))} <h3>Total: ${total}</h3> </div> ); }

export default Cart;

// ========================== // src/Checkout.js import React from 'react'; import { loadStripe } from '@stripe/stripe-js'; import { Elements, CardElement, useStripe, useElements } from '@stripe/react-stripe-js';

const stripePromise = loadStripe('YOUR_STRIPE_PUBLIC_KEY');

function CheckoutForm({ cart, setCart }) { const stripe = useStripe(); const elements = useElements();

const handleSubmit = async (e) => { e.preventDefault(); if (!stripe || !elements) return;

const { error, paymentMethod } = await stripe.createPaymentMethod({
  type: 'card',
  card: elements.getElement(CardElement),
});

if (!error) {
  alert('Payment Successful!');
  setCart([]);
} else {
  alert(error.message);
}

};

return ( <form onSubmit={handleSubmit} style={{ marginTop: '20px' }}> <h2>Checkout</h2> <CardElement /> <button type="submit" disabled={!stripe} style={{ marginTop: '10px' }}>Pay</button> </form> ); }

function Checkout({ cart, setCart }) { return ( <Elements stripe={stripePromise}> <CheckoutForm cart
