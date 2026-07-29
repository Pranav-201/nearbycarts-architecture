> [!NOTE]
> This repository is a **public showcase** of NearbyCarts for portfolio and technical evaluation.

nearbycarts.in
>
> The **production codebase is maintained in a private repository**. This repository contains the product overview, system architecture, engineering decisions and representative code samples without exposing proprietary business logic.

<div align="center">

<!-- Animated capsule banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,100:6366f1&height=220&section=header&text=NearbyCarts&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Hyperlocal%20Commerce%20Platform&descAlignY=55&descSize=20" width="100%"/>

<!-- Animated typing subtitle -->
<a href="#">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=6366F1&center=true&vCenter=true&width=600&lines=Discover+what's+near+you.+Instantly.;Google+Maps+%2B+OLX+%2B+Marketplace;Built+with+MERN+%2B+Geospatial+Indexing" alt="Typing SVG" />
</a>

<br/>

<!-- Badges -->
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Geospatial-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Startup India](https://img.shields.io/badge/Recognized%20by-Startup%20India-FF6B00?style=for-the-badge)

![Users](https://img.shields.io/badge/Users-500%2B-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)

</div>

---

## 📍 What is NearbyCarts?

**NearbyCarts** is a location-aware hyperlocal marketplace that connects nearby buyers with local sellers, enabling instant product discovery based on real-time location — not city-wide or nationwide search.

> Think **Google Maps + OLX + Marketplace**, built for local communities.

Instead of waiting days for delivery from a national e-commerce site, NearbyCarts lets you find a notebook, a bicycle, or a chair from a seller **within 5 km**, right now.

<div align="center">

| ❌ Traditional Marketplaces | ✅ NearbyCarts |
|---|---|
| Delivery takes days | Instant local discovery |
| Local stores stay invisible | Sellers are visible on the map |
| Shipping charges apply | No middleman, no shipping |
| Small vendors can't compete | Any vendor gets a storefront, free |

</div>

---

## ✨ Core Features

<table>
<tr>
<td width="50%" valign="top">

### 🛒 Buyer Dashboard
- 🔍 Search & filter products
- 📌 Discover nearby sellers instantly
- 💬 Chat / contact sellers directly
- ❤️ Save favorites
- 📄 Detailed product views

</td>
<td width="50%" valign="top">

### 🏪 Seller Dashboard
- ➕ Create & edit product listings
- 🖼️ Upload multiple images
- 📦 Manage inventory in real time
- 📬 View buyer inquiries
- 👤 Manage seller profile

</td>
</tr>
</table>

### 🔐 Authentication
Secure **JWT-based** stateless auth with password hashing, protected routes, and role-based access control.

### 🌐 Geolocation — The Heart of NearbyCarts

```json
{
  "location": {
    "type": "Point",
    "coordinates": [73.8567, 18.5204]
  }
}
```

Every product is geo-tagged using the browser's `navigator.geolocation` API and stored with a **MongoDB `2dsphere` index**, enabling lightning-fast **"nearby" queries** instead of scanning the entire database.

---

## 🔄 How It Works

```mermaid
flowchart LR
    A[📱 User Opens App] --> B[📍 Location Permission]
    B --> C[🌐 Coordinates Captured]
    C --> D[🔌 Backend API Call]
    D --> E[🍃 MongoDB Geospatial Query]
    E --> F[📦 Nearby Products Fetched]
    F --> G[🖥️ Rendered as Frontend Cards]

    style A fill:#0ea5e9,color:#fff
    style B fill:#6366f1,color:#fff
    style C fill:#8b5cf6,color:#fff
    style D fill:#a855f7,color:#fff
    style E fill:#47A248,color:#fff
    style F fill:#f59e0b,color:#fff
    style G fill:#10b981,color:#fff
```

### System Architecture

```mermaid
flowchart TD
    R[⚛️ React Frontend] --> API[🔌 REST API]
    API --> EX[🚂 Express Server]
    EX --> CT[🧩 Controllers]
    CT --> SV[⚙️ Services]
    SV --> DB[(🍃 MongoDB Atlas)]
    DB --> SV
    SV --> CT
    CT --> EX
    EX --> R
```

---

## 🧰 Tech Stack

<div align="center">

![React](https://img.shields.io/badge/-React-20232A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/-TailwindCSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Axios](https://img.shields.io/badge/-Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/-Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/-Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white)
![JWT](https://img.shields.io/badge/-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Cloudinary](https://img.shields.io/badge/-Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)
![Vercel](https://img.shields.io/badge/-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/-Render-46E3B7?style=flat-square&logo=render&logoColor=white)

</div>

---

## 📡 API Reference

<details>
<summary><b>🔑 Authentication</b></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/register` | Register a new user |
| `POST` | `/login` | Login and receive JWT |

</details>

<details>
<summary><b>📦 Products</b></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/products` | Get all products |
| `POST` | `/products` | Create a new product |
| `PUT` | `/products/:id` | Update a product |
| `DELETE` | `/products/:id` | Delete a product |

</details>

<details>
<summary><b>📍 Nearby & Search</b></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/products/nearby` | Get products within radius |
| `GET` | `/search` | Search products by keyword |
| `GET` | `/profile` | Get logged-in user profile |

</details>

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/your-username/nearbycarts.git
cd nearbycarts

# 2. Install dependencies (backend)
cd server
npm install

# 3. Install dependencies (frontend)
cd ../client
npm install

# 4. Set up environment variables
# Create a .env file inside /server with:
# MONGO_URI=your_mongodb_atlas_uri
# JWT_SECRET=your_jwt_secret
# CLOUDINARY_URL=your_cloudinary_url

# 5. Run backend
cd ../server
npm run dev

# 6. Run frontend
cd ../client
npm run dev
```

<details>
<summary><b>🗺️ Example: Nearby Products Query (MongoDB)</b></summary>

```javascript
// controllers/productController.js
const getNearbyProducts = async (req, res) => {
  try {
    const { lat, lng, radius = 5000 } = req.query; // radius in meters

    const products = await Product.find({
      location: {
        $near: {
          $geometry: {
            type: "Point",
            coordinates: [parseFloat(lng), parseFloat(lat)],
          },
          $maxDistance: parseInt(radius),
        },
      },
    }).populate("seller", "name rating");

    res.status(200).json({ success: true, count: products.length, products });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};

module.exports = { getNearbyProducts };
```

```javascript
// models/Product.js
const mongoose = require("mongoose");

const productSchema = new mongoose.Schema(
  {
    title: { type: String, required: true },
    description: String,
    price: { type: Number, required: true },
    category: { type: String, required: true },
    images: [String],
    seller: { type: mongoose.Schema.Types.ObjectId, ref: "User", required: true },
    location: {
      type: { type: String, enum: ["Point"], default: "Point" },
      coordinates: { type: [Number], required: true }, // [lng, lat]
    },
  },
  { timestamps: true }
);

productSchema.index({ location: "2dsphere" });

module.exports = mongoose.model("Product", productSchema);
```

</details>

---

## 🏆 Impact

<div align="center">

| 🏆 Recognition | 👥 Users | 📍 Model | ⚡ Focus |
|---|---|---|---|
| Startup India | 500+ served | Hyperlocal marketplace | Low-latency geolocation search |

</div>


## 🎤 at the end

> *"NearbyCarts is a Startup India–recognized hyperlocal commerce platform that enables users to discover and buy products from nearby sellers using real-time geolocation, MongoDB geospatial indexing, and a scalable React + Node.js architecture."*

---


## 📄 License

This project is licensed under the **MIT License**.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,100:0ea5e9&height=120&section=footer"/>



</div>
