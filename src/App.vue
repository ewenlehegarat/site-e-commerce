<script>
  import Nav from './components/Nav.vue'
  import products from './components/products.vue';

  export default{
    components:{
      Nav,
      products
    },
    data(){
      return{
        tri: "date",
        filtre: "tous",

        produits: [
          { nom: "Display Pikachu", type: "display", prix: 120 },
          { nom: "Booster Charizard", type: "booster", prix: 5 },
          { nom: "ETB Mew", type: "etb", prix: 50 }
        ],
        display:[
          {
            id: 1,
            name: "Display Écarlate et Violet",
            image: "img/display/display_ev1.png",
            price: 214.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 2,
            name: "Display Évolutions à Paldea",
            image: "img/display/display_ev2.png",
            price: 239.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 3,
            name: "Display Évolutions Flammes Obsidiennes",
            image: "img/display/display_ev3.png",
            price: 249.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 4,
            name: "Display Faille Paradoxe",
            image: "img/display/display_ev4.png",
            price: 249.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 5,
            name: "Display Forces Temporelles",
            image: "img/display/display_ev5.png",
            price: 274.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 6,
            name: "Display Mascarades Crépusculaier",
            image: "img/display/display_ev6.png",
            price: 229.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 7,
            name: "Display Couronne Stellaire",
            image: "img/display/display_ev7.png",
            price: 229.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 8,
            name: "Display Étincelles Déferlantes",
            image: "img/display/display_ev8.png",
            price: 214.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 9,
            name: "Display Aventure Ensemble",
            image: "img/display/display_ev9.png",
            price: 189.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 10,
            name: "Display Rivalités Destinées",
            image: "img/display/display_ev10.png",
            price: 299.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 11,
            name: "Display Méga-Évolution",
            image: "img/display/display_me1.png",
            price: 199.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          },
          {
            id: 12,
            name: "Display Flammes Fantasmagoriques",
            image: "img/display/display_me2.png",
            price: 219.99,
            quantity: 20,
            quantitySelected: 0,
            type: "display"
          }
        ],
        etb:[
          {
            id: 1,
            name: "Etb Miraidon Écarlate et Violet",
            image: "img/etb/etb_miraidon_ev1.png",
            price: 159.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 2,
            name: "Etb Koraidon Écarlate et Violet",
            image: "img/etb/etb_koraidon_ev1.png",
            price: 189.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 3,
            name: "Etb Koraidon Écarlate et Violet",
            image: "img/etb/etb_koraidon_ev1.png",
            price: 189.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 4,
            name: "Etb Évolutions à Paldea",
            image: "img/etb/etb_ev2.png",
            price: 189.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 5,
            name: "Etb Flamme Obsidiennes",
            image: "img/etb/etb_ev3.png",
            price: 189.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 6,
            name: "Etb 151",
            image: "img/etb/etb_ev3.5.png",
            price: 189.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 7,
            name: "Etb Rugit-Lune Faille Paradoxe",
            image: "img/etb/etb_ev4.png",
            price: 99.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 8,
            name: "Etb Garde-de-fer Faille Paradoxe",
            image: "img/etb/etb_garde_de_fer_ev4.png",
            price: 89.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 9,
            name: "Etb Destinées de Paldea",
            image: "img/etb/etb_ev4.5.png",
            price: 129.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 10,
            name: "Etb Serpente-Eau Forces Temporelles",
            image: "img/etb/etb_serpente_eau_ev5.png",
            price: 139.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 11,
            name: "Etb Vert-de-Fer Forces Temporelles",
            image: "img/etb/etb_vert_de_fer_ev5.png",
            price: 99.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 12,
            name: "Etb Mascarade Crépusculaire",
            image: "img/etb/etb_ev6.png",
            price: 84.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 13,
            name: "Etb Fable Nébuleuse",
            image: "img/etb/etb_ev6.5.png",
            price: 74.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 14,
            name: "Etb Couronne Stellaire",
            image: "img/etb/etb_ev7.png",
            price: 79.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 15,
            name: "Etb Étincelles Déferlantes",
            image: "img/etb/etb_ev8.png",
            price: 109.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 16,
            name: "Etb Évolutions Prismatiques",
            image: "img/etb/etb_ev8.5.png",
            price: 99.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 17,
            name: "Etb Aventure Ensemble",
            image: "img/etb/etb_ev9.png",
            price: 74.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 18,
            name: "Etb Rivalités Destinées",
            image: "img/etb/etb_ev10.png",
            price: 134.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 19,
            name: "Etb Foudre Noire",
            image: "img/etb/etb_foudre_noire_ev10.5.png",
            price: 69.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 20,
            name: "/Etb Flamme Blanche",
            image: "img/etb/etb_flamme_blanche_ev10.5.png",
            price: 74.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 21,
            name: "Etb Mega Lucario Méga-Évolution",
            image: "img/etb/etb_mega_lucario_me1.png",
            price: 84.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 22,
            name: "Etb Mega Gardevoir Méga-Évolution",
            image: "img/etb/etb_mega_gardevoir_me1.png",
            price: 74.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 23,
            name: "Etb Flammes Fantasmagoriques",
            image: "img/etb/etb_me2.png",
            price: 69.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          },
          {
            id: 24,
            name: "Etb Héros Transcendants",
            image: "img/etb/etb_me2.5.png",
            price: 74.99,
            quantity: 20,
            quantitySelected: 0,
            type: "etb"
          }
        ],
        booster:[
          {
            id: 1,
            name: "Booster Écarlate et Violet",
            image: "img/booster/booster_ev1.png",
            price: 5.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 2,
            name: "Booster Évolutions à Paldea",
            image: "img/booster/booster_ev2.png",
            price: 6.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 3,
            name: "Booster Flammes Obsidiennes",
            image: "img/booster/booster_ev3.png",
            price: 6.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 4,
            name: "Booster 151",
            image: "img/booster/booster_ev3.5.png",
            price: 14.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 5,
            name: "Booster Faille Paradoxe",
            image: "img/booster/booster_ev4.png",
            price: 5.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 6,
            name: "Booster Destinées de Paldea",
            image: "img/booster/booster_ev4.5.png",
            price: 13.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 7,
            name: "Booster Forces Temporelles",
            image: "img/booster/booster_ev5.png",
            price: 6.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 8,
            name: "Booster Mascarade Crépusculaire",
            image: "img/booster/booster_ev6.png",
            price: 6.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 9,
            name: "Booster Fable Nébuleuse",
            image: "img/booster/booster_ev6.5.png",
            price: 5.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 10,
            name: "Booster Couronne Stellaire",
            image: "img/booster/booster_ev7.png",
            price: 6.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 11,
            name: "Booster Étincelles Déferlantes",
            image: "img/booster/booster_ev8.png",
            price: 6.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 12,
            name: "Booster Évolutions Prismatiques",
            image: "img/booster/booster_ev8.5.png",
            price: 8.49,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 13,
            name: "Booster Aventure Ensemble",
            image: "img/booster/booster_ev9.png",
            price: 4.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 14,
            name: "Booster Rivalités Destinées",
            image: "img/booster/booster_ev10.png",
            price: 9.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 15,
            name: "Booster Foudre Noire",
            image: "img/booster/booster_foudre_noire_ev10.5.png",
            price: 7.49,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 16,
            name: "Booster Flamme Blanche",
            image: "img/booster/booster_flamme_blanche_ev10.5.png",
            price: 7.49,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 17,
            name: "Booster Méga-Évolution",
            image: "img/booster/booster_me1.png",
            price: 5.99,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 18,
            name: "Booster Flammes Fantasmagoriques",
            image: "img/booster/booster_me2.png",
            price: 7.49,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          },
          {
            id: 19,
            name: "Booster Héros Transcendants",
            image: "img/booster/booster_me2.5.png",
            price: 7.49,
            quantity: 20,
            quantitySelected: 0,
            type: "booster"
          }
        ],
        cart: JSON.parse(localStorage.getItem('cart')) || []
      }
    },
    computed:{
      products(){
        return [...this.display, ...this.etb, ...this.booster]
      },
      produitsFiltres() {
        let liste = [...this.products]
        if (this.filtre !== "tous") {
          liste = liste.filter(p => p.type === this.filtre)
        }
        // fonction pour enlever le premier mot
        const removeFirstWord = (name) => name.split(' ').slice(1).join(' ')
        if (this.tri === "az") {
          liste.sort((a,b) =>
            removeFirstWord(a.name).localeCompare(removeFirstWord(b.name))
          )
        }
        if (this.tri === "za") {
          liste.sort((a,b) =>
            removeFirstWord(b.name).localeCompare(removeFirstWord(a.name))
          )
        }
        if (this.tri === "prixc") {
          liste.sort((a,b) => a.price - b.price)
        }
        if (this.tri === "prixd") {
          liste.sort((a,b) => b.price - a.price)
        }
        return liste
      }
    },
    methods:{
      addToCart(id){
        const product = this.products.find(p => p.id === id)
        if(product.quantity > 0){
          product.quantity--
          const existingProduct = this.cart.find(p => p.id === id)
          if(existingProduct){
            existingProduct.quantitySelected++
          } else {
            this.cart.push({
              ...product,
              quantitySelected: 1
            })
          }
        }
      },
      removeFromCart(product){
        const index = this.cart.findIndex(p => p.name === product.name)

        if(index !== -1){
          this.cart.splice(index,1)
        }
      },
      increaseQuantity(product){
        const item = this.cart.find(p => p.name === product.name)

        if(item){
          item.quantitySelected++
        }
      },
      decreaseQuantity(product){
        const item = this.cart.find(p => p.name === product.name)

        if(item){
          item.quantitySelected--

          if(item.quantitySelected <= 0){
            this.removeFromCart(item)
          }
        }
      }
    },
    filters: {
      capitalize: function (value) {
        if (!value) return ''
        value = value.toString()
        return value.charAt(0).toUpperCase() + value.slice(1)
      }
    },
    watch: {
      cart: {
        deep: true,
        handler(newCart) {
          localStorage.setItem('cart', JSON.stringify(newCart))
        }
      }
    },
  }
</script>

<template>
  <Nav :products="cart"
    @remove-product="removeFromCart"
    @increase-quantity="increaseQuantity"
    @decrease-quantity="decreaseQuantity"
  >
  </Nav>
  <main>
    <div class="df_filtre">
      <select v-model="tri">
        <option value="date">Date de sortie</option>
        <option value="az">A à Z</option>
        <option value="za">Z à A</option>
        <option value="prixd">Prix décroissant</option>
        <option value="prixc">Prix croissant</option>
      </select>
      <select v-model="filtre">
        <option value="tous">Tous</option>
        <option value="display">Display</option>
        <option value="etb">Etb</option>
        <option value="booster">Booster</option>
      </select>
    </div>
    <div class="bloc">
      <products
        v-for="product in produitsFiltres"
        :key="product.id"
        :id="product.id"
        :name="product.name"
        :image="product.image"
        :price="product.price"
        :quantity="product.quantity"
        @selected="addToCart"
      />
    </div>
  </main>
</template>

<style>
  @import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,100..1000;1,9..40,100..1000&display=swap');

  *{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: "DM Sans", sans-serif;
  }

  :root{
    --Grey-400:  #78909C;
    --Grey-50: #FAFAFA;
    --Blue-Grey-100: #CFD8DC;
    --Deep-Purple-500: #673AB7;
  }

  body{
    background-color: rgb(185, 185, 185);
  }

  nav{
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: var(--Deep-Purple-500);
    padding: 8px 12px;
    color: var(--Grey-50);

    .logo{
      display: flex;
      justify-content: center;
      align-items: center;
      width: 40px;
      height: 40px;
      padding: 8px;
      background-color: var(--Grey-50);
      border-radius: 50%;
      
      ion-icon{
        font-size: 35px;
        color: var(--Deep-Purple-500);
      }
    }
    .right{
      position: relative;
      display: flex;
      gap: 8px;

      ion-icon{
        color: var(--Grey-50);
        font-size: 25px;
        cursor: pointer;
        transition: color ease 300ms;
      }
    }
    .right:hover{
      ion-icon{
        color: var(--Blue-Grey-100);
      }
    }
    .panier{
      position: fixed;
      background-color: var(--Deep-Purple-500);
      border: 2px solid var(--Grey-50);
      width: 200px;
      height: 250px;
      overflow-x: hidden;
      top: 45px;
      right: 32px;
      padding: 8px;
      
      ion-icon{
        position: sticky;
        top: 0;
        left: 100%;
        cursor: pointer;
        font-size: 20px;
        transition: color ease 500ms;
      }
      .icon_trash:hover{
        color: rgb(217, 0, 0);
      }
      h2{
        font-size: 22px;
        position: absolute;
        top: 8px;
        left: 8px;
      }
      h3, h5{
        font-size: 16px;
        text-align: center;
      }
      h4{
        font-size: 14px;
        font-weight: 300;
        text-align: center;
      }
      p{
        position: absolute;
        top: 50%;
        translate: 0 -50%;
        margin-left: 10px;
      }
      img{
        width: 100%;
      }
      .df{
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 8px;
        margin: 4px 0 0 30px;

        button{
          padding: 2px 8px;
          cursor: pointer;
          border: none;
          border-radius: 4px;
          background-color: var(--Grey-50);
        }
      }
      .total_price{
        border-top: 1px solid var(--Grey-50);
        margin-top: 16px;
        padding: 8px 0;
      }
    }
  }
  main{
    display: flex;
    flex-direction: column;
    gap: 16px;
    padding: 32px 16px;

    .df_filtre{
      display: flex;
      flex-direction: column;
      gap: 8px;

      select{
        width: 100%;
        background-color: var(--Deep-Purple-500);
        color: var(--Grey-50);
        border: none;
        padding: 8px 4px;
        border-radius: 4px;
        font-size: 17px;
        cursor: pointer;
      }
    }
    .bloc{
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
  
      .case{
        width: 100%;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        background-color: var(--Deep-Purple-500);
        padding: 16px 8px;
        border-radius: 8px;
        gap: 8px;
        color: var(--Grey-50);
  
        h2{
          text-align: center;
          font-size: 18px;
        }
        img{
          width: 100px;
        }
        button{
          padding: 8px 16px;
          border: 2px solid var(--Grey-50);
          border-radius: 8px;
          background-color: var(--Deep-Purple-500);
          color: var(--Grey-50);
          cursor: pointer;
          transition: background-color ease 300ms, color ease 300ms;
        }
        button:hover, button:active{
          background-color: white;
          border-color: var(--Deep-Purple-500);
          color: var(--Deep-Purple-500);
        }
      }
    }
  }

  @media screen and (min-width: 600px) {
    main{
      .bloc{
        .case{
          width: 45%;
        }
      }
    }
  }

  @media screen and (min-width: 800px) {
    nav{
      padding: 8 16px;
    }
    main{
      padding: 32px 24px;

      .df_filtre{
        flex-direction: row;
        select{
          width: 300px;
        }
      }
      .bloc{
        .case{
          width: 30%;
        }
      }
    }
  }

  @media screen and (min-width: 1440px) {
    nav{
      padding: 8 32px;
    }
    main{
      padding: 32px;
    }
  }
</style>