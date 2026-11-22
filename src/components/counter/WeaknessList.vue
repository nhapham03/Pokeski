<script setup lang="ts">
import { computed } from "vue";
import { getWeaknesses, type PokemonTypeName } from "../../utils/typeChart";
import TypeBadge from "../shared/TypeBadge.vue";

const props = defineProps<{
  types: PokemonTypeName[];
}>();

const weaknesses = computed(() => getWeaknesses(props.types));
</script>

<template>
  <section class="px-4 py-2">
    <h3 class="mb-2 text-xs font-bold uppercase tracking-wide text-pink-700">
      Weak against
    </h3>

    <p v-if="weaknesses.length === 0" class="text-sm text-pink-700">
      No weaknesses.
    </p>

    <div v-else class="flex flex-wrap gap-2">
      <div
        v-for="w in weaknesses"
        :key="w.type"
        class="flex items-center gap-1"
      >
        <TypeBadge :type="w.type" />
        <span
          v-if="w.multiplier > 2"
          class="text-xs font-semibold text-pink-900"
        >
          {{ w.multiplier.toFixed(2) }}×
        </span>
      </div>
    </div>
  </section>
</template>
