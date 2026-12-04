<script setup>
import { ref } from 'vue';

const props = defineProps({
	start: { type: Number, default: 0 },
});

const count = ref(props.start);
</script>

<template>
	<div class="inline-flex items-center gap-4">
		<button
			class="h-10 w-10 cursor-pointer rounded bg-blue-600 text-xl text-white hover:bg-blue-700"
			@click="count--"
		>
			-
		</button>
		<span class="min-w-8 text-center text-xl font-bold">{{ count }}</span>
		<button
			class="h-10 w-10 cursor-pointer rounded bg-blue-600 text-xl text-white hover:bg-blue-700"
			@click="count++"
		>
			+
		</button>
	</div>
</template>
