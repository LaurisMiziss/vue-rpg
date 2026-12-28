<script setup>
    import { defineProps } from 'vue'

    const props = defineProps({
        label: {
            type: String,
            default: "Health"
        },
        icon: {
            type: String,
            default: ""
        },
        value: {
            type: Number,
            default: 100,
        },
        max: {
            type: Number,
            default: 100
        },
        percent: {
            type: Number,
            default: 100
        },
        color: {
            type: String,
            default: "green"
        }
    })

</script>

<template>
        <p>{{ `${props.icon}  ${props.label} - ${ props.value } / ${ props.max }` }}</p>
        <div class="bar">
            <div
                class="bar-fill"
                :style="{
                    width: `${(props.value / props.max) * 100}%`,
                    backgroundColor: props.color
                }"
            />
            <span>{{ props.percent }}%</span>
        </div>
</template>

<style scoped>
    .bar {
        position: relative;
        width: 250px;
        height: 25px;
        background-color: #333;
        border-radius: 6px;
        overflow: hidden;
    }

    .bar-fill {
        height: 100%;
        transition: width 0.3s ease, background-color 0.3s ease;
    }

    .bar span {
        position: absolute;
        inset: 0;
        display: grid;
        place-items: center;
        color: white;
        font-weight: bold;
        text-shadow: 1px 1px 3px black;
    }
</style>