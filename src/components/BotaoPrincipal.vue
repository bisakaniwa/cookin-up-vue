<script lang="ts">
export default {
  props: {
    texto: { type: String, required: true }
  }
}
</script>

<template>
  <button class="paragrafo-lg botao">
    {{ texto }}
  </button>
</template>

<style scoped>
.botao {
  background-color: var(--coral);
  color: var(--creme);
  padding: 0.5rem 1rem;
  border-radius: 35px;
  font-size: 23px;
  font-weight: 700;;
  box-shadow: 4px 4px 15px 0px rgba(255, 115, 76, 0.25);
  cursor: pointer;
  transition: 0.2s;
  width: 19.5rem;
  height: 3.5rem;
}
.botao:hover {
  background: var(--ocre-hover, #D1451E);
}
</style>
