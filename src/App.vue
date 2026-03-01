<template>
  <div class="container">
    <header>
      <h1>🏭 Factory Manager Pro</h1>
      <div :class="['status-badge', online ? 'online' : 'offline']">
        {{ online ? '● Conectado ao Java' : '○ Java Desconectado' }}
      </div>
    </header>

    <div class="grid">
      <section class="card">
        <h2>🚀 Otimização</h2>
        <button @click="calcularOtimizacao" class="btn-primary">
          Calcular Melhor Lucro
        </button>
 

        <div v-if="resultado" class="result">
          <p><strong>Sugestão de Produção:</strong></p>
          <ul>
            <li v-for="(qtd, nome) in resultado.itemsToProduce" :key="nome">
              {{ nome }}: {{ qtd }} un
            </li>
          </ul>
          <p class="total">Lucro: R$ {{ resultado.totalEstimatedValue.toFixed(2) }}</p>
        </div>
      </section>



      <section class="card">
        <h2>📦 Estoque Atual</h2>
        <table>
          <thead>
            <tr>
              <th>Material</th>
              <th>Estoque</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="m in materiais" :key="m.id">
              <td>{{ m.name }}</td>
              <td>{{ m.stockQuantity }}</td>
            </tr>
          </tbody>
        </table>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const API = 'http://localhost:8099/api';
const materiais = ref([]);
const resultado = ref(null);
const online = ref(false);

const carregarDados = async () => {
  try {
    const res = await axios.get(`${API}/materials`);
    materiais.value = res.data;
    online.value = true;
  } catch (err) {
    online.value = false;
    console.error("Erro ao buscar materiais:", err);
  }
};

const calcularOtimizacao = async () => {
  try {
    const res = await axios.get(`${API}/production/optimize`);
    resultado.value = res.data;
  } catch (err) {
    alert("Erro ao calcular! O Java está rodando na porta 8099?");
  }
};



onMounted(carregarDados);
</script>

<style scoped>
.container { max-width: 900px; margin: 0 auto; font-family: system-ui, sans-serif; padding: 20px; }
.status-badge { font-size: 0.8em; margin-bottom: 20px; }
.online { color: green; }
.offline { color: red; }
.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
.card { border: 1px solid #ddd; padding: 20px; border-radius: 10px; box-shadow: 2px 2px 10px rgba(0,0,0,0.05); }
.btn-primary { background: #42b983; color: white; border: none; padding: 12px; border-radius: 5px; cursor: pointer; width: 100%; font-weight: bold; }
table { width: 100%; border-collapse: collapse; margin-top: 10px; }
th, td { text-align: left; padding: 8px; border-bottom: 1px solid #eee; }
.result { margin-top: 20px; background: #f0fff4; padding: 10px; border-radius: 5px; }
.total { font-weight: bold; font-size: 1.2em; color: #2f855a; }
</style>