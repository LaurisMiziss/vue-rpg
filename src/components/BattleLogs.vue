<script setup>
    import { ref, computed, defineProps, defineEmits } from "vue"

    const props = defineProps({
        logs: Array
    })

    const emit = defineEmits(['clear-logs'])

    const showLogs = ref(true)

    const lastFiveLogs = computed(() => props.logs.slice(0, 5))
</script>

<template>
    <div v-if="showLogs">
        <div
            v-if="lastFiveLogs.length === 0"
        >
            No events yet.
        </div>

        <div
            v-else
            v-for="log in lastFiveLogs"
            :key="log.id"
        >
            <p>{{ log.message }}</p>
        </div>
    </div>

    <button
        @click="() => showLogs = !showLogs"
    >
        {{ showLogs ? "Hide" : "Show" }} Logs
    </button>
    <button
        @click="emit('clear-logs')"
    >
        Clear Logs
    </button>
</template>