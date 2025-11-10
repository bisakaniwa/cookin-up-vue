<script lang="ts">
import type { PropType } from 'vue';
import { obterReceitas } from '@/http';
import type IReceita from '@/interfaces/IReceita';
import BotaoPrincipal from './BotaoPrincipal.vue';
import ReceitasEncontradas from './ReceitasEncontradas.vue';
import NenhumaReceitaEncontrada from './NenhumaReceitaEncontrada.vue';
import { itensDeLista1EstaoEmLista2 } from '@/operacoes/listas';

export default {
  props: {
    ingredientes: { type: Array as PropType<string[]>, required: true },
  },
  data() {
    return {
      receitas: [] as IReceita[],
    }
  },
  async created() {
    const resposta = await obterReceitas();

    this.receitas = resposta.filter((receita) => {
      const possoFazerReceita = itensDeLista1EstaoEmLista2(receita.ingredientes, this.ingredientes);

      return possoFazerReceita;
    })
  },
  components: { ReceitasEncontradas, NenhumaReceitaEncontrada, BotaoPrincipal },
  emits: ['editar-lista']
}
</script>

<template>
  <section class="mostrar-receitas">
    <h1 class="cabecalho titulo-receitas">
      Receitas
    </h1>
    <p class="paragrafo-lg receitas-encontradas">
      Resultados encontrados: {{ receitas.length }}
    </p>

    <ReceitasEncontradas v-if="receitas.length" :receitas="receitas" />

    <NenhumaReceitaEncontrada v-else />

    <BotaoPrincipal @click="$emit('editar-lista')" texto="Editar lista" />
  </section>
</template>

<style scoped>
.mostrar-receitas {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.titulo-receitas {
  color: var(--verde-medio, #3D6D4A);
  margin-bottom: 1.5rem;
}

.receitas-encontradas {
  color: var(--verde-medio, #3D6D4A);
  margin-bottom: 0.5rem;
}
</style>
