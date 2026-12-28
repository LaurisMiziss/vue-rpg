<script setup>
  import { ref, computed } from 'vue'
  import CharacterStatus from './components/CharacterStatus.vue'
  import CharacterControls from './components/CharacterControls.vue'
  import Inventory from './components/Inventory.vue'
  import BattleLogs from './components/BattleLogs.vue'

  const maxHealth = 100
  const maxArmor = 50
  let logId = 0
  
  const characterName = ref('')
  const characterNameConfirmed = ref(false)
  const health = ref(maxHealth)
  const armor = ref(maxArmor)
  const inventory = ref([
        {
            id: 1,
            name: 'Small Health Potion',
            icon: '🧪',
            type: 'health',
            amount: 10,
            quantity: 5
        },
        {
            id: 2,
            name: 'Large Health Potion',
            icon: '❤️',
            type: 'health',
            amount: 30,
            quantity: 3
        },
        {
            id: 3,
            name: 'Armor Kit',
            icon: '🔧',
            type: 'armor',
            amount: 20,
            quantity: 3
        },
        {
            id: 4,
            name: 'Elixir',
            icon: '✨',
            type: 'both',
            amount: 100,
            quantity: 1,
        }
    ])
  const logs = ref([])

  const isDead = computed(() => health.value <= 0)
  const isHealthFull = computed(() => health.value === maxHealth)
  const isArmorFull = computed(() => armor.value === maxArmor)

  function takeDamage(amount = 10) {
    if (isDead.value) return

    const absorbed = Math.min(armor.value, amount)
    const hpDamage = Math.min(health.value, amount - absorbed)

    armor.value -= absorbed
    health.value -= hpDamage

    if (absorbed > 0) {
        updateLog(`Armor absorbed ${absorbed}.`)
    }

    if (hpDamage > 0) {
        updateLog(`${characterName.value} lost ${hpDamage} HP.`)
    }

    updateLog(`${characterName.value} received ${amount} damage.`)

    if (isDead.value) {
        updateLog(`${characterName.value} died.`)
    }
  }

  function randomInt(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min
  }

  function takeRandomDamage() {
    if (isDead.value) return

    const damage = randomInt(1, 30)
    takeDamage(damage)
  }

  function heal(amount = 10) {
    if (isDead.value) return
    const healBorder = health.value + amount
    if (healBorder > maxHealth) amount = maxHealth - health.value
    health.value = Math.min(maxHealth, health.value + amount)

    updateLog(`Restored ${amount} HP.`)
  }

  function repairArmor(amount = 10) {
    if (isDead.value) return
    const repairBorder = Math.max(maxArmor, armor.value + amount)
    if (repairBorder > maxArmor) amount = maxArmor - armor.value
    armor.value = Math.min(maxArmor, armor.value + amount)

    updateLog(`Repaired ${amount} armor.`)
  }
    
  function reset() {
    health.value = maxHealth
    armor.value = maxArmor
    updateLog(`${characterName.value} HP and armor fully restored.`)
  }

  function useItem(item) {
    item.quantity--
    
    if (item.quantity === 0) {
      inventory.value = inventory.value.filter(invItem => invItem.id !== item.id)
    }

    if (item.type === "health") heal(item.amount)
    if (item.type === "armor") repairArmor(item.amount)
    if (item.type === "both") reset()

    updateLog(`${characterName.value} used ${item.name}.`)
  }

  function updateLog(message) {
    logs.value.unshift({
      id: ++logId,
      message      
    })
  }

  function clearLog() {
    logs.value = []
  }
</script>

<template>
  <div>

    <div
      v-if="!characterNameConfirmed"
    >
      <input 
        v-model="characterName"
        maxlength="32"
        placeholder="Enter your character name..."
      />
      <button
        @click="characterNameConfirmed = !characterNameConfirmed"
      >
        Confirm
      </button>
    </div>

    <div v-else>

      <div>

        <CharacterStatus 
          :characterName="characterName"
          :health="health"
          :maxHealth="maxHealth"
          :armor="armor"
          :maxArmor="maxArmor"
        />

        <CharacterControls
          :isDead="isDead"
          :isHealthFull="isHealthFull"
          :isArmorFull="isArmorFull "
          @take-damage="takeDamage"
          @take-random-damage="takeRandomDamage"
          @heal="heal"
          @repair-armor="repairArmor"
          @reset="reset"
        />

        <Inventory
          :inventory="inventory"
          :isDead="isDead"
          :isFull="{isHealthFull, isArmorFull}"
          @use-item="useItem"
        />

        <BattleLogs
          :logs="logs"
          @clear-logs="clearLog"
        />
      </div>

    </div>

  </div>
</template>
