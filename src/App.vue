<template>
  <div id="app" class="font-sans p-5 bg-gray-100 flex flex-col gap-5">

    <!-- Mensagem de boas-vindas -->
    <div v-if="showWelcomeMessage" class="text-center bg-green-600 text-white p-3 rounded-lg shadow-md mb-1 font-semibold transition-opacity duration-1000 opacity-100">
      <h2 class="text-xl mb-1">Seja bem-vindo ao Mini Mercado de Frutas!</h2>
      <p class="text-lg">Compre frutas sem precisar sair de casa, com apenas um clique!</p>
    </div>

    <!-- Catalogo de frutas -->
    <FruitCatalog @add-to-cart="addToCart" class="bg-white p-4 rounded-lg shadow-md mb-8" />

    <!-- Carrinho de compras -->
    <ShoppingCart
      :cart="cart"
      @remove-from-cart="removeFromCart"
      @clear-cart="clearCart"
      @checkout="checkout"
      class="bg-white p-4 rounded-lg shadow-md mb-8"
    />

    <!-- Se o carrinho estiver vazio -->
    <div v-if="cart.length === 0" class="text-center bg-gray-200 p-5 rounded-lg shadow-md flex flex-col items-center">
      <h3 class="text-2xl font-bold mb-2">Tem alguma reclamação ou dúvida?</h3>
      <p class="text-lg mb-2">Entre em contato com o fornecedor!</p>
      <p class="text-lg">
        Email:
        <a href="mailto:fornecedor@mercadodafruta.com" class="text-black no-underline hover:underline">fornecedor@gmail.com</a>
      </p>
      <p class="text-lg">
        Telefone: <a href="tel:+551112345678" class="text-black no-underline hover:underline">(+258) 8634 - 73300</a>
      </p>
    </div>

    <!-- Checkout -->
    <OrderCheckout
      v-if="showCheckout"
      :cart="cart"
      @purchase-completed="purchaseCompleted"
      @cancel-checkout="cancelCheckout"
      class="bg-white p-4 rounded-lg shadow-md mb-8"
    />
  </div>
</template>

<script>
import ShoppingCart from "./components/ShoppingCart.vue";
import FruitCatalog from "./components/FruitCatalog.vue";
import OrderCheckout from "./components/OrderCheckout.vue";

export default {
  components: {
    ShoppingCart,
    FruitCatalog,
    OrderCheckout,
  },
  data() {
    return {
      cart: [],
      showCheckout: false,
      showWelcomeMessage: true,
    };
  },
  methods: {
    addToCart(fruit) {
      this.cart.push(fruit);
    },
    removeFromCart(fruit) {
      const index = this.cart.findIndex((item) => item.id === fruit.id);
      if (index !== -1) {
        this.cart.splice(index, 1);
      }
    },
    clearCart() {
      this.cart = [];
      this.showCheckout = false;
    },
    checkout() {
      if (this.cart.length > 0) {
        this.showCheckout = true;
      } else {
        alert("O carrinho está vazio. Adicione itens para finalizar a compra.");
      }
    },
    purchaseCompleted() {
      this.cart = [];
      this.showCheckout = false;
      alert("Compra completada com sucesso!");
    },
    cancelCheckout() {
      this.cart = [];
      this.showCheckout = false;
      alert("Carrinho limpo e finalização de compra cancelada!");
    },
  },
};
</script>


