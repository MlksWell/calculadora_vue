<template>
  <div class="calculator">
    <h1>🧮 Calculadora Aritmética</h1>
    
    <div class="input-group">
      <label>Primeiro Número</label>
      <input 
        type="number" 
        v-model.number="numero1"
        placeholder="Digite o primeiro número"
      />
    </div>

    <div class="input-group">
      <label>Segundo Número</label>
      <input 
        type="number" 
        v-model.number="numero2"
        placeholder="Digite o segundo número"
      />
    </div>

    <div class="input-group">
      <label>Operação Aritmética</label>
      <select v-model="operacao">
        <option value="soma">➕ Soma (+)</option>
        <option value="subtracao">➖ Subtração (-)</option>
        <option value="multiplicacao">✖️ Multiplicação (×)</option>
        <option value="divisao">➗ Divisão (÷)</option>
      </select>
    </div>

    <div class="result-area">
      <div class="result-label">RESULTADO</div>
      <div class="result-value">{{ resultadoFormatado }}</div>
      <div v-if="mensagemErro" class="error-message">{{ mensagemErro }}</div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      numero1: 0,
      numero2: 0,
      operacao: 'soma',
      mensagemErro: ''
    }
  },
  computed: {
    resultado() {
      this.mensagemErro = '';
      
      const n1 = this.numero1;
      const n2 = this.numero2;
      
      if (isNaN(n1) || isNaN(n2)) {
        this.mensagemErro = 'Por favor, insira números válidos';
        return null;
      }

      switch(this.operacao) {
        case 'soma':
          return n1 + n2;
        case 'subtracao':
          return n1 - n2;
        case 'multiplicacao':
          return n1 * n2;
        case 'divisao':
          if (n2 === 0) {
            this.mensagemErro = 'Divisão por zero não é permitida!';
            return null;
          }
          return n1 / n2;
        default:
          return 0;
      }
    },
    resultadoFormatado() {
      if (this.resultado === null) return '---';
      return Number.isInteger(this.resultado) ? this.resultado : this.resultado.toFixed(4);
    }
  }
}
</script>

<style scoped>
.calculator {
  background: white;
  border-radius: 20px;
  padding: 40px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.3);
  max-width: 500px;
  width: 100%;
  margin: 20px;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 28px;
}

.input-group {
  margin-bottom: 25px;
}

label {
  display: block;
  margin-bottom: 8px;
  color: #555;
  font-weight: 500;
}

input, select {
  width: 100%;
  padding: 12px 15px;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  font-size: 16px;
  transition: all 0.3s ease;
}

input:focus, select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.result-area {
  margin-top: 30px;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  text-align: center;
}

.result-label {
  color: rgba(255,255,255,0.9);
  font-size: 14px;
  margin-bottom: 10px;
}

.result-value {
  color: white;
  font-size: 36px;
  font-weight: bold;
  word-break: break-word;
}

.error-message {
  color: #ffeb3b;
  margin-top: 10px;
  font-size: 14px;
  font-weight: bold;
}

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
</style>