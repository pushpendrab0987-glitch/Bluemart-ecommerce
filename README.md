# Just-testing
export default function EcommerceWebsite() { const products = [ { id: 1, name: "Fresh Tomatoes", price: "₹40/kg", image: "https://images.unsplash.com/photo-1546094096-0df4bcaaa337?q=80&w=1200&auto=format&fit=crop", }, { id: 2, name: "Organic Potatoes", price: "₹30/kg", image: "https://images.unsplash.com/photo-1518977676601-b53f82aba655?q=80&w=1200&auto=format&fit=crop", }, { id: 3, name: "Fresh Onions", price: "₹35/kg", image: "https://images.unsplash.com/photo-1508747703725-719777637510?q=80&w=1200&auto=format&fit=crop", }, ];

return ( <div className="min-h-screen bg-gradient-to-b from-blue-950 via-blue-900 to-blue-700 text-white"> {/* Navbar */} <nav className="flex items-center justify-between px-8 py-5 border-b border-blue-400/30 backdrop-blur-md"> <h1 className="text-3xl font-extrabold tracking-wide"> BlueMart </h1>

<div className="flex gap-6 text-lg">
      <a href="#home" className="hover:text-cyan-300 transition">
        Home
      </a>
      <a href="#products" className="hover:text-cyan-300 transition">
        Products
      </a>
      <a href="#delivery" className="hover:text-cyan-300 transition">
        Delivery
      </a>
      <a href="#contact" className="hover:text-cyan-300 transition">
        Contact
      </a>
    </div>
  </nav>

  {/* Hero Section */}
  <section
    id="home"
    className="flex flex-col items-center justify-center text-center px-6 py-24"
  >
    <h2 className="text-5xl md:text-6xl font-black leading-tight max-w-4xl">
      Fast Same-Day Delivery For Your Daily Needs
    </h2>

    <p className="mt-6 text-lg text-blue-100 max-w-2xl">
      Order groceries, vegetables, and essentials with lightning-fast
      delivery right to your doorstep.
    </p>

    <button className="mt-8 bg-cyan-400 hover:bg-cyan-300 text-black font-bold px-8 py-4 rounded-2xl text-lg shadow-2xl transition">
      Shop Now
    </button>
  </section>

  {/* Same Day Delivery Banner */}
  <section
    id="delivery"
    className="mx-6 md:mx-20 bg-blue-800/60 border border-cyan-300/20 rounded-3xl p-8 shadow-2xl"
  >
    <div className="grid md:grid-cols-2 gap-8 items-center">
      <div>
        <h3 className="text-4xl font-bold text-cyan-300">
          Same-Day Delivery
        </h3>

        <p className="mt-4 text-blue-100 text-lg leading-relaxed">
          Place your order before 4 PM and receive it the same day.
          Real-time order tracking and quick delivery support included.
        </p>

        <ul className="mt-6 space-y-3 text-blue-50">
          <li>✔ Delivery within a few hours</li>
          <li>✔ Live order tracking</li>
          <li>✔ Easy cash on delivery option</li>
          <li>✔ Fresh products guarantee</li>
        </ul>
      </div>

      <div className="bg-blue-950/50 rounded-3xl p-8 border border-cyan-200/20">
        <h4 className="text-2xl font-bold mb-6 text-cyan-300">
          Delivery Information
        </h4>

        <div className="space-y-4">
          <input
            type="text"
            placeholder="Enter your location"
            className="w-full px-4 py-3 rounded-xl bg-blue-900 border border-blue-400 focus:outline-none focus:ring-2 focus:ring-cyan-300"
          />

          <select className="w-full px-4 py-3 rounded-xl bg-blue-900 border border-blue-400 focus:outline-none focus:ring-2 focus:ring-cyan-300">
            <option>Choose Delivery Slot</option>
            <option>10 AM - 1 PM</option>
            <option>1 PM - 4 PM</option>
            <option>4 PM - 7 PM</option>
          </select>

          <button className="w-full bg-cyan-400 hover:bg-cyan-300 text-black font-bold py-3 rounded-xl transition">
            Confirm Delivery
          </button>
        </div>
      </div>
    </div>
  </section>

  {/* Products */}
  <section id="products" className="px-6 md:px-16 py-20">
    <h3 className="text-4xl font-bold text-center mb-14 text-cyan-300">
      Featured Products
    </h3>

    <div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-10">
      {products.map((product) => (
        <div
          key={product.id}
          className="bg-blue-900/70 rounded-3xl overflow-hidden border border-blue-300/20 shadow-2xl hover:scale-105 transition"
        >
          <img
            src={product.image}
            alt={product.name}
            className="h-64 w-full object-cover"
          />

          <div className="p-6">
            <h4 className="text-2xl font-bold">{product.name}</h4>
            <p className="mt-2 text-cyan-300 text-xl font-semibold">
              {product.price}
            </p>

            <button className="mt-5 w-full bg-cyan-400 hover:bg-cyan-300 text-black font-bold py-3 rounded-2xl transition">
              Add to Cart
            </button>
          </div>
        </div>
      ))}
    </div>
  </section>

  {/* Footer */}
  <footer
    id="contact"
    className="mt-16 border-t border-blue-400/20 px-8 py-10 text-center bg-blue-950/50"
  >
    <h4 className="text-2xl font-bold text-cyan-300">BlueMart</h4>
    <p className="mt-3 text-blue-100">
      Fast Delivery • Fresh Products • Trusted Service
    </p>

    <div className="mt-5 flex justify-center gap-6 text-blue-200">
      <a href="#">Instagram</a>
      <a href="#">Facebook</a>
      <a href="#">WhatsApp</a>
    </div>

    <p className="mt-6 text-sm text-blue-300">
      © 2026 BlueMart. All rights reserved.
    </p>
  </footer>
</div>

); }

/*

HOW TO USE THIS WEBSITE

1. Open GitHub.


2. Create a new repository.


3. Name it: bluemart-ecommerce


4. Upload this file as App.js


5. Create project using:



npm create vite@latest

6. Choose React.


7. Replace App.jsx with this code.


8. Run:



npm install npm run dev

======================== DEPLOYMENT URL OPTIONS

You can deploy it free on:

1. https://vercel.com


2. https://netlify.com


3. https://pages.github.com



Suggested website URL: https://bluemart-delivery.vercel.app

======================== FEATURES

✔ Blue modern UI ✔ Same-day delivery section ✔ Product cards ✔ Mobile responsive ✔ Delivery slot selector ✔ Add to cart buttons ✔ Fast loading design */
