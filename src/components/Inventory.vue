<script setup>
    import { ref, computed, defineProps, defineEmits } from 'vue'
    import InventoryItem from './InventoryItem.vue'

    const props = defineProps({
        inventory: {
            type: Array,
            default: []
        },
        isDead: Boolean,
        isFull: Object
    })

    const emit = defineEmits(['use-item'])

    const showInventory = ref(true)

    const totalItems = computed(() => props.inventory.reduce((totalQuantity, item) => totalQuantity + item.quantity, 0))
    function statIsFull (itemType) {
        if (itemType === "health") return props.isFull.isHealthFull
        if (itemType === "armor") return props.isFull.isArmorFull
        return props.isFull.isHealthFull && props.isFull.isArmorFull
    }

    // @use-item="emit('use-item', $event)" you mentioned, but I decided to do like this
    function useItem(item) {
        emit('use-item', item)
    }
</script>

<template>
    <div>

        <div v-if="showInventory">
            <p>🎒 Inventory {{ totalItems }}</p>

            <div v-if="!totalItems">
                <p>Inventory is empty.</p>
            </div>

            <div v-else>
                <div 
                    v-for="item in props.inventory"
                    :key="item.id"
                >
                    <InventoryItem
                        :item="item"
                        :disabled="isDead || statIsFull(item.type)"
                        @use-item="useItem"
                    />
                </div>
            </div>

        </div>

        <button @click="() => showInventory = !showInventory">{{  showInventory ? "Hide" : "Show" }} Inventory</button>

    </div>
</template>