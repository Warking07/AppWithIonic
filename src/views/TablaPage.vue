<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-menu-button color="primary"></ion-menu-button>
        </ion-buttons>
        <ion-title>Tabla de Multiplicar</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tabla</ion-title>
        </ion-toolbar>
      </ion-header>

      <div id="container">
        <ion-input v-model.number="numero" type="number" placeholder="Número para multiplicar"></ion-input>
        <ion-button expand="block" @click="generarTabla">Generar Tabla</ion-button>
        <ion-list v-if="mostrarTabla">
          <ion-item v-for="i in 13" :key="i">
            {{ numero }} x {{ i }} = {{ numero * i }}
          </ion-item>
        </ion-list>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { IonButtons, IonContent, IonHeader, IonMenuButton, IonPage, IonTitle, IonToolbar, IonInput, IonButton, IonList, IonItem } from '@ionic/vue';

const numero = ref(1);
const mostrarTabla = ref(false);

const generarTabla = () => {
  mostrarTabla.value = true;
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
