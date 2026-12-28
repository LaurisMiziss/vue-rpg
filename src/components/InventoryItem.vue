<script setup>
    import { computed, defineProps, defineEmits } from 'vue'

    const props = defineProps({
        item: Object,
        disabled: Boolean
    })

    const emit = defineEmits(['use-item'])

    const descByStatus =  computed(() => {
        const { type, amount } = props.item

        if (type === "health") return `Heals ${amount} HP`
        if (type === "armor") return `Repairs ${amount} armor`

        return "Fully restores your HP and armor"
    })
</script>

<template>
    <div>
        <p>{{ `${props.item.icon} ${props.item.name}` }}</p>
        <p>{{ descByStatus }}</p>
        <p>Quantity: {{ props.item.quantity }}</p>
        <button
            @click="emit('use-item', props.item)"
            :disabled="props.disabled"
        >
            Use Item
        </button>
    </div>
</template>