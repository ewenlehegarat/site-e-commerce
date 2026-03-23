<script>
    export default {
        name: 'products',
        props: {
            id: Number,
            name: String,
            image: String,
            price: Number,
            quantity: Number
        },
        methods: {
            selected() {
            this.$emit('selected', this.id);
            }
        }
    };
</script>

<template>
  <div class="case">
    <img :src="image" :alt="name">
    <h2>{{ name }}</h2>
    <h3>{{ price }} €</h3>
    <p>Quantité disponible: {{ quantity }}</p>
    <button @click="selected">Ajouter au panier</button>
  </div>
</template>