<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Data Cryptocurrency</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <ion-card>
        <ion-card-header>
          <ion-card-title>Daftar Cryptocurrency</ion-card-title>
          <ion-card-subtitle>Data dari API Coinlore</ion-card-subtitle>
        </ion-card-header>

        <ion-card-content>
          <p>
            Aplikasi ini menampilkan data cryptocurrency berupa rank, name,
            symbol, dan price_usd.
          </p>

          <ion-button expand="block" @click="ambilDataCrypto">
            Refresh
          </ion-button>
        </ion-card-content>
      </ion-card>

      <ion-list v-if="dataCrypto.length > 0">
        <ion-item v-for="crypto in dataCrypto" :key="crypto.id">
          <ion-label>
            <p>Rank</p>
            <h2>{{ crypto.rank }}</h2>
          </ion-label>

          <ion-label>
            <p>{{ crypto.name }}</p>
            <h2>{{ crypto.symbol }}</h2>
          </ion-label>

          <ion-label>
            <p>USD</p>
            <h2>{{ crypto.price_usd }}</h2>
          </ion-label>
        </ion-item>
      </ion-list>

      <ion-card v-else>
        <ion-card-content class="pesan">
          Tekan tombol <b>Refresh</b> untuk menampilkan data cryptocurrency.
        </ion-card-content>
      </ion-card>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';

import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardSubtitle,
  IonCardContent,
  IonButton,
  IonList,
  IonItem,
  IonLabel
} from '@ionic/vue';

interface Crypto {
  id: string;
  rank: number;
  name: string;
  symbol: string;
  price_usd: string;
}

const dataCrypto = ref<Crypto[]>([]);

async function ambilDataCrypto(): Promise<void> {
  const url: string = 'https://api.coinlore.net/api/tickers/';

  const response = await fetch(url);
  const hasil = await response.json();

  dataCrypto.value = hasil.data.slice(0, 10);
}
</script>

<style scoped>
ion-card {
  margin-bottom: 16px;
}

ion-button {
  margin-top: 12px;
}

ion-item {
  --background: #fff3c4;
  margin-bottom: 4px;
  border-radius: 6px;
}

ion-label {
  text-align: center;
}

ion-label p {
  font-size: 12px;
  margin-bottom: 4px;
}

ion-label h2 {
  font-size: 18px;
  font-weight: bold;
}

.pesan {
  text-align: center;
  color: gray;
}
</style>