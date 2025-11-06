<template>
  <div class="order-checkout p-5 bg-white rounded-lg shadow-md">
    <h2 class="text-2xl font-bold mb-5">Finalizar Compra</h2>

    <div class="checkout-summary mt-5">
      <ul class="mb-5">
        <li
          v-for="(item, index) in cart"
          :key="index"
          class="flex justify-between p-3 border border-gray-300 rounded-lg mb-2"
        >
          <span class="text-base text-gray-800">{{ item.name }}</span>
          <span class="text-base font-semibold text-gray-900">{{ item.price }} MZN</span>
        </li>
      </ul>

      <div class="total text-center text-xl font-bold text-gray-900 mt-5">
        Total: <strong>{{ totalPrice }} MZN</strong>
      </div>

      <div class="action-buttons flex justify-center gap-4 mt-5">
        <button
          @click="openAuthenticationForm"
          class="bg-green-600 hover:bg-green-700 text-white py-2 px-4 rounded-md"
        >
          Finalizar Compra
        </button>
        <button
        @click="cancelCheckout"
        type="button"
        class="bg-red-600 hover:bg-red-700 text-white py-2 px-4 rounded-md"
>
  Cancelar
</button>

      </div>
    </div>

    <div
      v-if="showAuthenticationForm"
      class="authentication-form mt-7 p-5 bg-gray-100 rounded-lg shadow-md"
    >
      <h3 class="text-xl font-bold mb-5">Informações de Pagamento</h3>

      <form @submit.prevent="confirmOrder" class="space-y-4">
        <div>
          <label class="block mb-1 font-semibold">Nome Completo</label>
          <input
            type="text"
            v-model="userInfo.name"
            required
            class="w-full p-2 border border-gray-300 rounded-md"
          />
        </div>

        <div>
          <label class="block mb-1 font-semibold">E-mail</label>
          <input
            type="email"
            v-model="userInfo.email"
            required
            class="w-full p-2 border border-gray-300 rounded-md"
          />
        </div>

        <div>
          <label class="block mb-1 font-semibold">Método de Pagamento</label>
          <select
            v-model="paymentMethod"
            required
            class="w-full p-2 border border-gray-300 rounded-md"
          >
            <option value="mobile">Carteira Móvel</option>
            <option value="bank">Método Bancário</option>
          </select>
        </div>

        <div v-if="paymentMethod === 'mobile'">
          <label class="block mb-1 font-semibold">Escolha a Carteira Móvel</label>
          <div class="custom-select flex flex-col gap-2">
            <div
              class="select-option flex items-center p-2 border border-gray-300 rounded-md cursor-pointer"
              @click="selectMobileProvider('mpesa')"
            >
              <img
                v-if="userInfo.mobileProvider === 'mpesa'"
                :src="require('@/assets/mpesa.png')"
                alt="M-Pesa"
                class="w-8 mr-2"
              />
              M-Pesa
            </div>
            <div
              class="select-option flex items-center p-2 border border-gray-300 rounded-md cursor-pointer"
              @click="selectMobileProvider('emola')"
            >
              <img
                v-if="userInfo.mobileProvider === 'emola'"
                :src="require('@/assets/emola.png')"
                alt="Emola"
                class="w-8 mr-2"
              />
              Emola
            </div>
            <div
              class="select-option flex items-center p-2 border border-gray-300 rounded-md cursor-pointer"
              @click="selectMobileProvider('mkesh')"
            >
              <img
                v-if="userInfo.mobileProvider === 'mkesh'"
                :src="require('@/assets/mkesh.png')"
                alt="M-Kesh"
                class="w-8 mr-2"
              />
              M-Kesh
            </div>
          </div>

          <label class="block mb-1 font-semibold mt-4">Número de Telefone</label>
          <input
            type="text"
            v-model="userInfo.mobileNumber"
            required
            class="w-full p-2 border border-gray-300 rounded-md"
          />
        </div>

        <div v-if="paymentMethod === 'bank'">
          <label class="block mb-1 font-semibold">Escolha o Banco</label>
          <div class="custom-select flex flex-col gap-2">
            <div
              class="select-option flex items-center p-2 border border-gray-300 rounded-md cursor-pointer"
              @click="selectBankProvider('visa')"
            >
              <img
                v-if="userInfo.bankProvider === 'visa'"
                :src="require('@/assets/mastercard-visa.png')"
                alt="Visa / MasterCard"
                class="w-8 mr-2"
              />
              Visa / MasterCard
            </div>
          </div>

          <label class="block mb-1 font-semibold mt-4">Número da Conta Bancária</label>
          <input
            type="text"
            v-model="userInfo.bankAccount"
            required
            class="w-full p-2 border border-gray-300 rounded-md"
          />
          <label class="block mb-1 font-semibold mt-4">Chave de Confirmação</label>
          <input
            type="text"
            v-model="userInfo.bankConfirmKey"
            required
            class="w-full p-2 border border-gray-300 rounded-md"
          />
        </div>

        <button
          type="submit"
          class="w-full bg-green-600 hover:bg-green-700 text-white py-2 px-4 rounded-md"
        >
          Confirmar Compra
        </button>
        <button
          @click="closeAuthenticationForm"
          class="w-full bg-red-600 hover:bg-red-700 text-white py-2 px-4 rounded-md mt-2"
        >
          Cancelar
        </button>
      </form>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  props: {
    cart: Array,
  },
  data() {
    return {
      userInfo: {
        name: "",
        email: "",
        mobileNumber: "",
        mobileProvider: "mpesa",
        bankAccount: "",
        bankConfirmKey: "",
        bankProvider: "visa",
      },
      paymentMethod: "mobile",
      showAuthenticationForm: false,
    };
  },
  computed: {
    totalPrice() {
      return this.cart.reduce((total, item) => total + item.price, 0).toFixed(2);
    },
  },
  methods: {
    openAuthenticationForm() {
      this.showAuthenticationForm = true;
    },
    closeAuthenticationForm() {
      this.showAuthenticationForm = false;
    },
    cancelCheckout() {
    this.$emit("cancel-checkout"); // avisa o App.vue para limpar o carrinho
    this.closeAuthenticationForm(); // fecha o formulário
  },
    async confirmOrder() {
      if (!this.validatePaymentInfo()) {
        alert("Por favor, preencha todas as informações corretamente.");
        return;
      }

      const orderData = {
        name: this.userInfo.name,
        email: this.userInfo.email,
        payment_method: this.paymentMethod,
        mobile_provider: this.userInfo.mobileProvider,
        mobile_number: this.userInfo.mobileNumber,
        bank_provider: this.userInfo.bankProvider,
        bank_account: this.userInfo.bankAccount,
        bank_confirm_key: this.userInfo.bankConfirmKey,
        total_price: this.totalPrice,
      };

      try {
        const response = await axios.post("/orders", orderData);

        if (response.data.success) {
          alert("Compra confirmada com sucesso!");
          this.closeAuthenticationForm();
        } else {
          alert("Erro ao confirmar a compra. Tente novamente.");
        }
      } catch (error) {
        alert("Erro ao processar a compra.");
        console.error(error);
      }
    },
    validatePaymentInfo() {
      if (this.paymentMethod === "mobile") {
        return this.userInfo.mobileNumber && this.userInfo.mobileProvider;
      } else if (this.paymentMethod === "bank") {
        return this.userInfo.bankAccount && this.userInfo.bankConfirmKey;
      }
      return false;
    },
    selectMobileProvider(provider) {
      this.userInfo.mobileProvider = provider;
    },
    selectBankProvider(provider) {
      this.userInfo.bankProvider = provider;
    },
  },
};
</script>
