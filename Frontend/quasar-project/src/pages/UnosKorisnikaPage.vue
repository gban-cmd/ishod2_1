<template>
  <q-page padding>
    <q-input label="Unesite ime" class="ime"/>
    <q-input label="Unesite prezime" class="prezime"/>
    
    <q-btn color="secondary" to="/" label="Spremi" no-caps @click="spremi()" />
  </q-page>
</template>

<script setup>
import {ref} from 'vue'
const podaci = []
const ime = data.ime.value()
const prezime = data.prezime.value()
function spremi(){ 
  podaci.append(ime+prezime)
  console.log(`Podaci su spremljeni`)
}

</script>
