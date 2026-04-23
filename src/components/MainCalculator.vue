<script setup>
import { ref, onMounted } from 'vue';
import ButtonsPanel from './ButtonsPanel.vue';
const num = ref(null);
const result = ref(null);
const numsStr = ref('');
const inputRef = ref(null);

const setValue = (value, symb) => {
    if (numsStr.value.length !== 0) {
        numsStr.value += symb;
    }
    numsStr.value += num.value;
    result.value += value;
    num.value = null;
}

onMounted(() => {
    inputRef.value.focus();
})
</script>

<template>
    <div class="calc-body">
        <div class="calc-main">
            <input class="main-input" ref="inputRef" v-model="num"/>
            <input class="main-input" v-model="result" readonly />
            <p>{{ numsStr }}</p>
            <ButtonsPanel :num="num" @setValue="setValue" />
        </div>
    </div>
</template>

<style scoped>
.calc-body {
    display: flex;
    align-items: center;
    width: 100vw;
    height: 100vh;
    background-color: aqua;
    background-image: url('../assets/back.jpeg');
    background-size: 100% 100%;
    background-repeat: no-repeat;
    padding: 0;
    margin: 0;
    justify-content: center;
}
.calc-main {
    display: flex;
    flex-direction: column;
    max-width: 300px;
    width: 100%;
    background-color: rgba(255, 255, 255, 0.2);
    padding: 30px;
    backdrop-filter: blur(60px);
    border-radius: 20px;
    box-shadow: 0 0 0.5px 0.5px #D1D1D6;
    height: 200px;
    justify-content: center;
}
.main-input {
    height: 25px;
    text-align: right;
    border: none;
    background: none;
}
input:focus {
    outline: none;
}
</style>