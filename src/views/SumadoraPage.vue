<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-menu-button color="primary"></ion-menu-button>
        </ion-buttons>
        <ion-title>Sumadora</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Sumadora</ion-title>
        </ion-toolbar>
      </ion-header>

      <div id="container">
        <ion-input v-model.number="num1" type="number" placeholder="Número 1"></ion-input>
        <ion-input v-model.number="num2" type="number" placeholder="Número 2"></ion-input>
        <ion-button expand="block" @click="sumar">Sumar</ion-button>
        <ion-label v-if="resultado !== null">Resultado: {{ resultado }}</ion-label>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { IonButtons, IonContent, IonHeader, IonMenuButton, IonPage, IonTitle, IonToolbar, IonInput, IonButton, IonLabel } from '@ionic/vue';

const num1 = ref(0);
const num2 = ref(0);
const resultado = ref<number | null>(null);

const sumar = () => {
  resultado.value = num1.value + num2.value;
};
</script>

<style scoped>
#container {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}
</style>
