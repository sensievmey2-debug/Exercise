
<script setup>
import { ref, computed } from 'vue'

const search = ref('')
const category = ref('All')
const cart = ref([])

const products = ref([
  {
    id: 1,
    name: 'Fresh Apple',
    price: 2.50,
    category: 'Fruit',
    image: 'https://images.unsplash.com/photo-1560806887-1e4cd0b6cbd6?w=500'
  },
  {
    id: 2,
    name: 'Sweet Orange',
    price: 1.80,
    category: 'Fruit',
    image: 'https://images.unsplash.com/photo-1547514701-42782101795e?w=500'
  },
  {
    id: 3,
    name: 'Fresh Banana',
    price: 1.50,
    category: 'Fruit',
    image: 'https://images.unsplash.com/photo-1571771894821-ce9b6c11b08e?w=500'
  },
  {
    id: 4,
    name: 'Fresh Strawberry',
    price: 3.50,
    category: 'Berry',
    image: 'https://images.unsplash.com/photo-1464965911861-746a04b4bca6?w=500'
  },
  {
    id: 5,
    name: 'Green Grapes',
    price: 2.80,
    category: 'Fruit',
    image: 'https://images.unsplash.com/photo-1537640538966-79f369143f8f?w=500'
  },
  {
    id: 6,
    name: 'Fresh Watermelon',
    price: 4.00,
    category: 'Fruit',
    image: 'https://images.unsplash.com/photo-1563114773-84221bd62daa?w=500'
  }
])

const filteredProducts = computed(() => {
  return products.value.filter(product => {
    const matchSearch = product.name
      .toLowerCase()
      .includes(search.value.toLowerCase())

    const matchCategory =
      category.value === 'All' ||
      product.category === category.value

    return matchSearch && matchCategory
  })
})

const cartCount = computed(() =>
  cart.value.reduce((total, item) => total + item.quantity, 0)
)

const cartTotal = computed(() =>
  cart.value.reduce((total, item) =>
    total + item.price * item.quantity, 0)
)

function addToCart(product) {
  const existing = cart.value.find(item => item.id === product.id)

  if (existing) {
    existing.quantity++
  } else {
    cart.value.push({ ...product, quantity: 1 })
  }

  alert(product.name + ' added to cart!')
}
</script>

<template>
  <div>
    <!-- Navbar -->
    <header class="navbar">
      <h2 class="logo">🍊 Fruit<span>Shop</span></h2>

      <nav>
        <a href="#home">home</a>
        <a href="#shop">Shop</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
         <a href="#favorite"></a>

      </nav>

      <div class="cart">
        🛒 Cart ({{ cartCount }})
      </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
      <div class="hero-content">
        <p class="tagline">100% FRESH & NATURAL</p>

        <h1>Eat Fresh,<br />
          Stay <span>Healthy!</span>
        </h1>

        <p>
          Enjoy the taste of nature with our fresh,
          delicious and healthy fruits.
        </p>

        <a href="#shop" class="shop-btn">Shop Now →</a>
      </div>

      <div class="hero-image">
        <img
          src="https://images.unsplash.com/photo-1610832958506-aa56368176cf?w=800"
          alt="Fresh fruit basket"
        />
      </div>
    </section>

    <!-- Features -->
    <section class="features">
      <div>🚚 <h3>Free Delivery</h3><p>On selected orders</p></div>
      <div>🌱 <h3>100% Organic</h3><p>Fresh and natural</p></div>
      <div>🍎 <h3>Fresh Fruits</h3><p>Best quality fruits</p></div>
      <div>💚 <h3>Healthy Life</h3><p>Eat healthy every day</p></div>
    </section>

    <!-- Shop Section -->
    <section class="shop-section" id="shop">
      <div class="section-title">
        <p>OUR PRODUCTS</p>
        <h2>Fresh Fruits Collection</h2>
        <span>Choose your favorite fresh fruits.</span>
      </div>

      <div class="filters">
        <input
          v-model="search"
          placeholder="🔍 Search fruits..."
        />

        <select v-model="category">
          <option>All</option>
          <option>Fruit</option>
          <option>Berry</option>
        </select>
      </div>

      <div class="products">
        <div
          class="product-card"
          v-for="product in filteredProducts"
          :key="product.id"
        >
          <img :src="product.image" :alt="product.name" />

          <div class="product-info">
            <h3>{{ product.name }}</h3>

            <div class="product-bottom">
              <h4>${{ product.price.toFixed(2) }}</h4>

              <button @click="addToCart(product)">
                + Add
              </button>
            </div>
          </div>
        </div>
      </div>

      <p v-if="filteredProducts.length === 0" class="empty">
        No fruits found.
      </p>
    </section>

    <!-- Cart Summary -->
    <section class="cart-summary">
      <h2>🛒 Your Shopping Cart</h2>
      <p>Total Items: {{ cartCount }}</p>
      <h3>Total Price: ${{ cartTotal.toFixed(2) }}</h3>
      <div v-for="item in cart" :key="item.id">
        {{ item.name }} × {{ item.quantity }}
      </div>
    </section>

    <!-- About -->
    <section class="about" id="about">
      <h2>About Our Fruit Shop</h2>
      <p>
        We provide fresh, delicious and high-quality fruits
        to help everyone enjoy a healthier lifestyle.
        Our mission is to bring nature's goodness to your home.
      </p>
    </section>

    <!-- Footer -->
    <footer id="contact">
      <h2>🍊 FruitShop</h2>
      <p>Fresh Fruits, Happy Life!</p>
      <p>Email: fruitshop@example.com</p>
      <p>© 2026 FruitShop. All Rights Reserved.</p>
    </footer>
  </div>
</template>
