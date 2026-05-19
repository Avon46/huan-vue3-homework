<script setup lang="ts">
import { computed, reactive, ref, watch } from 'vue'
const policyNo = ref('')
const result = ref('')
const errorMessage = ref('')
const loading = ref(false)

const normalPolicyNo = computed(() => policyNo.value.trim().toUpperCase())

watch(
  policyNo, () => {
    errorMessage.value = ''
  }
)

async function policyNoSubmit() {
  if (normalPolicyNo.value === '') {
    errorMessage.value = '請輸入保單號碼'
    result.value = ''
    return
  }
  loading.value = true
  errorMessage.value = ''
  result.value = ''
  setTimeout(() => {
    result.value = normalPolicyNo.value
    loading.value = false
  }, 800)
}
</script>

<template>
  <main>
    <h1>保單快速查詢</h1>
    <input v-model="policyNo" placeholder="請輸入保單號碼查詢資料"></input>
    <button @click="policyNoSubmit">查詢</button>
    <p v-if="loading">查詢中</p>
    <p v-else-if="errorMessage">{{ errorMessage }}</p>
    <p v-else-if="result">查詢結果: {{ result }}</p>
    <p v-else>尚無資料</p>
  </main>
</template>

<style scoped>
main {
  padding: 40px;
}

input {
  padding: 8px;
}
</style>