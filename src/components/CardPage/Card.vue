<script setup lang="ts">
import { ref } from 'vue';
import visual from "../../assets/images/06af8167-3e30-4687-b0a0-9cef3a6e8c83.png";
import g from "../../assets/images/G.webp";


const card = ref<HTMLDivElement | null>(null);
const glow = ref<HTMLDivElement | null>(null);
const isMouseInsideCard = ref(false)

const PERSPECTIVE_UPDATE_INTERVAL_IN_MILLISECONDS = 20

const distance = ref(0)
const center = ref()
const bounds = ref()

const lastMousePositionComputedAt = ref(new Date().getTime())

function rotateToMouse(e: MouseEvent) {
  bounds.value = card.value!.getBoundingClientRect()

  const mouseX = e.clientX;
  const mouseY = e.clientY;
  const leftX = mouseX - bounds.value.x;
  const topY = mouseY - bounds.value.y;

  center.value = {
    x: leftX - bounds.value.width / 2,
    y: topY - bounds.value.height / 2
  }
  distance.value = Math.sqrt(center.value.x ** 2 + center.value.y ** 2)
  lastMousePositionComputedAt.value = new Date().getTime()
}

function onMouseEnter() {
  isMouseInsideCard.value = true
}

function onMouseLeave() {
  isMouseInsideCard.value = false
  distance.value = 0
  center.value = undefined
  bounds.value = undefined

}

function onMouseMove(e: MouseEvent) {
  if (!isMouseInsideCard.value) return
  if (new Date().getTime() - lastMousePositionComputedAt.value < PERSPECTIVE_UPDATE_INTERVAL_IN_MILLISECONDS) return
  rotateToMouse(e)
}

</script>

<template>
  <div :style="{
    backgroundImage: `url(${visual})`,
    transform: (distance && center && bounds) ? `scale3d(1.07, 1.07, 1.07)     rotate3d(
      ${center.y / 100},
      ${-center.x / 100},
      0,
      ${Math.log(distance) * 2}deg
    )` : ``
  }" @mouseenter="onMouseEnter" @mouseleave="onMouseLeave" @mousemove="onMouseMove" class="card" ref="card">
    <div class="title">Adaptive Growth</div>
    <div class="spacer"></div>
    <div class="mana-cost">
      <img :src="g">
      <img :src="g">
      <img :src="g">
    </div>
    <div class="bottom">
      <div class="description">
        Draw 3 cards.
      </div>
    </div>
    <div :style="{
      backgroundImage: (distance && center && bounds) && `radial-gradient(
      circle at
      ${center.x * 2 + bounds.width / 2}px
      ${center.y * 2 + bounds.height / 2}px,
      #ffffff55,
      #0000000f
    )
  `
    }" ref="glow" class="glow" />
  </div>
</template>


<style scoped lang="scss">
.card {
  display: flex;
  align-items: center;
  flex-direction: column;
  gap: 6px;
  font-weight: bold;
  padding: 1em;
  color: #181a1a;
  font-family: "Chewy";
  border: 1px solid white;
  outline: 8px solid #333;

  overflow: hidden;

  width: 300px;
  height: 400px;
  box-shadow: 0 1px 5px #00000099;

  border-radius: 10px;
  background-size: cover;

  position: relative;

  transition-duration: 300ms;
  transition-property: transform, box-shadow;
  transition-timing-function: ease-out;
}

.card:hover {
  transition-duration: 150ms;
  box-shadow: 0 5px 20px 5px #00000044;
}

.card .glow {
  position: absolute;
  width: 100%;
  height: 100%;
  left: 0;
  top: 0;

  background-image: radial-gradient(circle at 50% -20%, #ffffff22, #0000000f);
}

.title {
  font-size: 20px;
  color: white;
  text-shadow: 0px 0px 5px black;
}

.spacer {
  height: 3px;
  background: linear-gradient(0.25turn, transparent, white, transparent);
  width: 100%;
}

.mana-cost {
  display: flex;
  gap: 4px;

  img {
    height: 16px;
  }
}

.bottom {
  flex: 1;
  display: flex;
  align-items: end;
  width: 100%;
}

.description {
  font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
  background-color:
    rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10px);
  width: 100%;
  border-radius: 6px;
  flex: 1;
  padding: 10px;

}
</style>