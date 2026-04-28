<script setup>
import { ref, onMounted } from 'vue';
import ButtonsPanel from './ButtonsPanel.vue';
const num = ref(null);
const result = ref(null);
const numsStr = ref('');
const inputRef = ref(null);
const symbols = ['+', '-', '*', '/'];

const focusOnInput = () => {
    inputRef.value.focus();
}

const setResult = () => {
    result.value = eval(numsStr.value.toString());
    if (!Number.isInteger(result.value)) result.value = result.value.toFixed(2);
    num.value = null;
    numsStr.value= '';
    focusOnInput();
}

const setValue = (value) => {
    let lastSymb = numsStr.value[numsStr.value.length - 1];
    let addSymb = '';
    if (symbols.includes(value)) {
        if (symbols.includes(lastSymb)) {
            numsStr.value = numsStr.value.slice(0, numsStr.value.length - 1);
            addSymb = value;
        } else {
            addSymb = (!lastSymb && result.value !== null) ? result.value + value : value;
        }
    } else {
        if (value === '.') {
            if (numsStr.value.length === 0 || symbols.includes(lastSymb)) addSymb = '0' + value;
            else {
                if (lastSymb === '.') addSymb = '';
                else if (!symbols.includes(lastSymb)) addSymb = value;
            };
        } else addSymb = value;
        // addSymb = value === '.' && (numsStr.value.length === 0 || symbols.includes(lastSymb)) ? '0' + value : value;
    }
    numsStr.value += addSymb;
    focusOnInput();
}

const clear = () => {
    result.value = null;
    num.value = null;
    numsStr.value = '';
    focusOnInput();
}

const backspace = () => {
    if (numsStr.value.length > 0) {
        numsStr.value = numsStr.value.slice(0, numsStr.value.length - 1);
    }
    focusOnInput();
}

onMounted(() => {
    focusOnInput();
})
</script>

<template>
    <div class="calc-body">
        <div class="calc-main">
            <input class="main-input" ref="inputRef" v-model="numsStr"/>
            <input class="main-input result" v-model="result" readonly />
            <ButtonsPanel @setValue="setValue" @clear="clear" @setResult="setResult" @backspace="backspace" />
        </div>
    </div>
</template>

<style scoped>
.calc-body {
    display: flex;
    align-items: center;
    width: 100vw;
    height: 100vh;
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
    height: max-content;
    justify-content: center;
    gap: 20px;
}
.main-input {
    height: 35px;
    text-align: right;
    border: none;
    background: none;
    font-size: 28px;
    color: #707070;
    font-weight: 500;
    font-family: 'Roboto', sans-serif !important;
}
.result {
    font-size: 38px;
    color: black;
    font-weight: 500;
}
input:focus {
    outline: none;
}
</style>