<script lang="ts">
import Tag from './Tag.vue';

export default {
  props: {
    ingrediente: { type: String, required: true },
  },
  components: { Tag },
  data() {
    return {
      selecionado: false,
    }
  },
  methods: {
    aoClicar() {
      this.selecionado = !this.selecionado;

      if (this.selecionado) {
        this.$emit('adicionar-ingrediente', this.ingrediente);
      } else {
        this.$emit('remover-ingrediente', this.ingrediente);
      }
    }
  },
  emits: ['adicionar-ingrediente', 'remover-ingrediente'],
};
</script>

<template>
  <button class="ingrediente" @click="aoClicar" :aria-pressed="selecionado">
    <Tag :texto="ingrediente" :ativa="selecionado" />
  </button>
</template>

<style scoped>
.ingrediente {
  cursor: pointer;
}
</style>
