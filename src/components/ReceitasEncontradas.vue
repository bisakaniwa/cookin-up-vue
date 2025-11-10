<script lang="ts">
import type IReceita from '@/interfaces/IReceita';
import CardReceita from './CardReceita.vue';
import type { PropType } from 'vue';

export default {
  props: {
    receitas: { type: [] as PropType<IReceita[]>, required: true },
  },
  components: { CardReceita },
}
</script>

<template>
  <div class="receitas-wrapper">
    <p class="paragrafo-lg informacoes">
      Veja as opções de receitas que encontramos com os ingredientes que você tem por aí!
    </p>

    <ul class="receitas">
      <li v-for="receita in receitas" :key="receita.nome">
        <CardReceita :receita="receita" />
      </li>
    </ul>
  </div>
</template>

<style scoped>
.receitas-wrapper {
  margin-bottom: 3.5rem;
}
.informacoes {
  margin-bottom: 2rem;
}
.receitas {
  margin-bottom: 1rem;
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

@media only screen and (max-width: 767px) {
  .receitas-wrapper {
    margin-bottom: 2rem;
  }
}
</style>
