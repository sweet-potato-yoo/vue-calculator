<script setup>
import { ref, defineProps, defineEmits } from 'vue';
const result = ref(null);
const numsStr = ref('');

const { num } = defineProps(['num']);
const emit = defineEmits(['setValue'])

const plusClicked = () => {
    if (num !== null) {
        result.value = Number(result.value) + Number(num);
        emit('setValue', result.value, '+');
    }
}

const minusClicked = () => {
    if (num.value !== null) {
        if (result.value === null) {
            
        }
        result.value = Number(result.value) - Number(num.value);
        addToHistory('-');
    }
}

const clear = () => {
    result.value = null;
    num.value = null;
    numsStr.value = '';
}
</script>

<template>
    <div class="frog"></div>
    <div class="buttons-main">
        <button class="simple-button" @click="plusClicked">+</button>
        <button class="simple-button" @click="minusClicked">-</button>
        <button class="simple-button" @click="clear">C</button>
    </div>
</template>

<style scoped>
.buttons-main {
    display: grid;
    grid-auto-flow: column;
    max-width: 300px;
    justify-content: space-evenly;
    align-items: center;
    flex-direction: column;
    position: relative;
}
.simple-button {
    border-radius: 50%;
    width: 40px;
    height: 40px;
    background-color: #56CB95;
    border: none;
    color: white;
    font-weight: 600;
}
.frog {
    position: absolute;
    width: 150px;
    height: 150px;
    background-image: url('../assets/frog.png');
    background-size: contain;
    top: -80px;
    left: 200px;
}
</style>