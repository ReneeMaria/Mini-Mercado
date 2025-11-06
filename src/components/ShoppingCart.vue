<template>
  <div class="cart m-5 p-5 bg-gray-100 rounded-lg shadow-md">
    <h2 class="text-center text-2xl text-gray-800 mb-5">Carrinho de Compras</h2>

    <ul class="mb-5">
      <li
        v-for="item in cart"
        :key="item.id"
        class="cart-item flex justify-between items-center p-3 border-b border-gray-300 mb-2"
      >
        <span class="item-name text-base text-gray-800">{{ item.name }}</span>
        <span class="item-price text-base text-gray-900">{{ item.price }} MZN</span>
        <button
          @click="removeFromCart(item)"
          class="btn remove-btn bg-red-600 hover:bg-red-700 text-white py-1 px-3 rounded-md text-sm"
        >
          Remover
        </button>
      </li>
    </ul>

    <p v-if="cart.length === 0" class="empty-cart text-center text-gray-500 text-lg">
      O carrinho está vazio.
    </p>

    <div v-if="cart.length > 0" class="action-buttons flex justify-center mt-5 gap-4">
      <button
        @click="checkout"
        class="btn checkout-btn bg-green-600 hover:bg-green-700 text-white py-2 px-4 rounded-md"
      >
        Finalizar Compra
      </button>
      <button
        @click="clearCart"
        class="btn clear-btn bg-yellow-500 hover:bg-yellow-600 text-white py-2 px-4 rounded-md"
      >
        Limpar Carrinho
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: ["cart"],
  methods: {
    removeFromCart(item) {
      this.$emit("remove-from-cart", item);
    },
    checkout() {
      this.$emit("checkout");
    },
    clearCart() {
      this.$emit("clear-cart");
    },
  },
};
</script>
