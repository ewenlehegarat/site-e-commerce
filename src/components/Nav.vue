<script>
    export default {
        props: {
            products: {
                type: Array,
                default: () => []
            }
        },
        data() {
            return {
                showPanier: false
            };
        },
        methods: {
            removeProduct(product){
                this.$emit("remove-product", product)
            },
            increase(product){
                this.$emit("increase-quantity", product)
            },
            decrease(product){
                this.$emit("decrease-quantity", product)
            }
        },
        computed:{
            totalPrice(){
            return this.products.reduce((total, product) => {
                return total + (product.price * product.quantitySelected)
            },0)
        }
        },
    };
</script>

<template>
  <nav>
    <div class="logo">
      <ion-icon name="moon"></ion-icon>
    </div>
    <div class="right">
      <ion-icon name="cart-outline" @click="showPanier = true"></ion-icon>
      <span class="cart-count" v-if="products.length">{{ products.length }}</span>
    </div>
    <div class="panier" v-if="showPanier">
        <ion-icon name="close-outline" @click="showPanier = false"></ion-icon>
        <h2>Panier :</h2>
        <p v-if="products.length === 0">Votre Panier est vide</p>
        <div v-else>
            <div v-for="product in products" :key="product.name" class="product-item">
                <img :src="product.image" :alt="product.name">
                <h3>{{ product.name }}</h3>
                <h4>{{ product.price }} €</h4>
                <div class="df">
                    <button @click="decrease(product)">-</button>
                    <h5>x{{ product.quantitySelected }}</h5>
                    <button @click="increase(product)">+</button>
                    <ion-icon name="trash-outline" @click="removeProduct(product)" class="icon_trash"></ion-icon>
                </div>
            </div>
            <div class="total_price">
                <h3>Prix total: {{ totalPrice.toFixed(2) }}€</h3>
            </div>
        </div>
    </div>
  </nav>
</template>