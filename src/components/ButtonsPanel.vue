<script setup>
const emit = defineEmits(['setValue', 'clear', 'setResult', 'backspace']);
import click from '../sound/click.mp3';
import croak from '../sound/frog-croak.mp3';
const audioClick = new Audio(click);
const audioCroak = new Audio(croak);

const buttonClick = (operation, ...args) => {
    audioClick.play();
    emit(operation, ...args);
}

const croakClick = () => {
    audioCroak.play();
}
</script>

<template>
    <div class="frog" @mouseenter="croakClick"></div>
    <div class="buttons-main">
        <button class="simple-button main" @click="buttonClick('clear')">CE</button>
        <button class="simple-button main" @click="buttonClick('backspace')"><img class="back" src="../assets/back.svg" /></button>
        <button class="simple-button main" @click="buttonClick('setValue', '/')">/</button>
        <button class="simple-button main" @click="buttonClick('setValue', '*')">*</button>
        <button class="simple-button main" @click="buttonClick('setValue', '7')">7</button>
        <button class="simple-button main" @click="buttonClick('setValue', '8')">8</button>
        <button class="simple-button main" @click="buttonClick('setValue', '9')">9</button>
        <button class="simple-button main" @click="buttonClick('setValue', '-')">-</button>
        <button class="simple-button main" @click="buttonClick('setValue', '4')">4</button>
        <button class="simple-button main" @click="buttonClick('setValue', '5')">5</button>
        <button class="simple-button main" @click="buttonClick('setValue', '6')">6</button>
        <button class="simple-button main" @click="buttonClick('setValue', '+')">+</button>
        <button class="simple-button main" @click="buttonClick('setValue', '1')">1</button>
        <button class="simple-button main" @click="buttonClick('setValue', '2')">2</button>
        <button class="simple-button main" @click="buttonClick('setValue', '3')">3</button>
        <button class="simple-button highlight-button flex3" @click="buttonClick('setResult')">=</button>
        <button class="simple-button main flex2" @click="buttonClick('setValue', '0')">0</button>
        <button class="simple-button main" @click="buttonClick('setValue', '.')">.</button>
    </div>
</template>

<style scoped>
.buttons-main {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr 1fr;
    grid-template-rows: 1fr 1fr 1fr 1fr 1fr;
    gap: 15px;
    grid-auto-flow: row;
}
.simple-button {
    border-radius: 10px;
    min-width: 60px;
    min-height: 60px;
    border: none;
    font-weight: 500;
    font-size: 22px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-basis: auto;
    font-family: inherit;
    border: outset;
}
.simple-button:active {
    border-style: none;
}
.flex2 {
    grid-column: span 2;
}
.flex3 {
    grid-row: span 2;
}
.main {
    color: #707070;
    background-color: #F3F3F3;
}
.highlight-button {
    background-color: #56CB95;
    color: white;
}
.back {
    width: 25px;
    height: 25px;
}
.frog {
    position: absolute;
    width: 150px;
    height: 150px;
    background-image: url('../assets/frog.png');
    background-size: contain;
    top: -110px;
    left: 200px;
    filter: drop-shadow(20px 20px 15px rgba(66, 66, 66, 0.3));
    transition: background-image 0.1s linear;
}
.frog:hover {
    background-image: url('../assets/giphy.png');
}
</style>