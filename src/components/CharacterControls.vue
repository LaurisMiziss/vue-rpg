<script setup>
    import { defineProps, defineEmits } from 'vue'

    const props = defineProps({
        isDead: Boolean,
        isHealthFull: Boolean,
        isArmorFull: Boolean
    })

    const emit = defineEmits(['take-damage', 'take-random-damage', 'heal', 'repair-armor', 'reset'])
</script>

<template>
    <div>

        <div v-if="!props.isDead">

            <button 
                @click="emit('take-damage', 10)"
            >
                Take Damage
            </button>

            <button
                @click="emit('take-random-damage')"
            >
                Take Random Damage
            </button>

            <button 
                @click="emit('heal', 10)"
                :disabled="props.isHealthFull"
            >
                Heal
            </button>

            <button 
                @click="emit('repair-armor', 10)"
                :disabled="props.isArmorFull"
            >
                Repair Armor
            </button>
        
        </div>
        
        <div v-else>
            <p>YOU DIED</p>
        </div>

        <button 
            @click="emit('reset')"
        >
            Reset
        </button>

    </div>
</template>