<template>
  <div class="catalog p-5 bg-white rounded-lg shadow-md">
    <h2 class="text-2xl text-center text-gray-800 mb-5">Catálogo de Frutas</h2>
    <div class="fruit-list flex flex-wrap justify-center gap-5">
      <div
  class="fruit-item flex flex-col justify-between items-center bg-gray-100 p-5 rounded-lg shadow-md transform transition-transform hover:scale-105 w-56"
  v-for="(fruit, index) in visibleFruits"
  :key="index"
>
<img
  :src="fruit.image"
  alt="Fruta"
  class="w-full h-80 object-contain rounded-md"
/>
<div class="fruit-details flex flex-col items-center gap-2 mt-3">
    <h3 class="text-lg text-gray-800">{{ fruit.name }}</h3>
    <p class="text-sm text-gray-500 text-center">{{ fruit.description }}</p>
    <button @click="addToCart(fruit)" class="add-to-cart-btn bg-green-600 hover:bg-green-700 text-white py-2 px-3 rounded-md w-full flex justify-center items-center gap-1 text-sm">
      <i class="fas fa-cart-plus"></i> Adicionar ao Carrinho
    </button>
    <div class="price mt-2 font-bold text-gray-900">{{ fruit.price }} MZN</div>
  </div>
</div>

    </div>

    <div v-if="fruits.length > visibleFruits.length" class="load-more mt-5 text-center">
      <button @click="loadMoreFruits" class="load-more-btn bg-green-700 hover:bg-green-800 text-white py-2 px-4 rounded-md text-base">
        + Mostrar mais frutas
      </button>
    </div>
  </div>
</template>

<script>
import bananaImg from "@/assets/banana.png";
import macaImg from "@/assets/maca.png";
import laranjaImg from "@/assets/laranja.png";
import ananasImg from "@/assets/ananas.png";
import mangaImg from "@/assets/manga.png"; 
import morangoImg from "@/assets/morango.png"; 

export default {
  data() {
    return {
      fruits: [
        { name: "Maçã", price: 100, description: "Fruta deliciosa e saudável", image: macaImg },
        { name: "Banana", price: 30, description: "Rica em potássio", image: bananaImg },
        { name: "Laranja", price: 50, description: "Saborosa e cheia de vitamina C", image: laranjaImg },
        { name: "Ananás", price: 80, description: "Exótica e cheia de vitaminas", image: ananasImg },
        { name: "Manga", price: 70, description: "Exótica e Saborosa", image: mangaImg },
        { name: "Morango", price: 200, description: "Doce e levemente acido", image: morangoImg }
      ],
      fruitsToShow: 4,
    };
  },
  computed: {
    visibleFruits() {
      return this.fruits.slice(0, this.fruitsToShow);
    },
  },
  methods: {
    addToCart(fruit) { this.$emit("add-to-cart", fruit); },
    loadMoreFruits() { this.fruitsToShow += 4; },
  },
};
</script>
