<script setup>
    import { computed, defineProps } from 'vue'
    import StarBar from './StarBar.vue'
    
    const props = defineProps({
        characterName: {
            type: String,
            default: 'Player'
        },
        health: {
            type: Number,
            default: 100,
        },
        maxHealth: {
            type: Number,
            default: 100
        },
        armor: {
            type: Number,
            default: 50
        },
        maxArmor: {
            type: Number,
            default: 50
        }
    })

    const status = computed(() => {
        if (props.health >= props.maxHealth) {
            return { text: '🟢 Healthy', class: 'healthy' }
        }

        if (props.health >= 31) {
            return { text: '🟡 Injured', class: 'injured' }
        }

        if (props.health >= 1) {
            return { text: '🔴 Critical', class: 'critical' }
        }

        return { text: '💀 Dead', class: 'dead' }
    })
    const totalProtection = computed(() => props.health + props.armor)
    const healthPercent = computed(() => Math.floor(props.health / props.maxHealth * 100))
    const armorPercent = computed(() => Math.floor(props.armor / props.maxArmor * 100))
</script>

<template>
    <div>
        
        <p>⚔️ Character Status</p>

        <p>Character name: {{ characterName ? characterName : "Unknown Hero" }}</p>
        
        <p>{{ `Total Protection: ${totalProtection} / ${maxHealth + maxArmor}` }}</p>

        <StarBar
            label="Health"
            icon="❤️"
            :value="health"
            :max="maxHealth"
            :percent="healthPercent"
            :color="'red'"
        />

        <StarBar
            label="Armor"
            icon="🛡️"
            :value="armor"
            :max="maxArmor"
            :percent="armorPercent"
            :color="'grey'"
        />

        <p
            :class="status.class"
        >
            {{ status.text }}
        </p>

    </div>
</template>