# ATIVIDADE PRÁTICA - MLP COM LLMs
## Demonstração Interativa dos Conceitos da Aula 6

---

## 🎯 OBJETIVO

Usar ChatGPT, Claude ou Gemini para **simular** e **visualizar** conceitos de MLP de forma interativa e didática.

**Duração:** 20-30 minutos  
**Formato:** Demonstração em sala + prática individual/grupos

---

## 📱 OPÇÃO 1: SIMULADOR DE XOR (Mais Simples)

### **O que fazer:**

Abra ChatGPT, Claude ou Gemini e cole este prompt:

```
Você é um simulador de rede neural MLP.

Vou te dar uma arquitetura e você vai simular o treinamento
e predição do problema XOR passo a passo.

ARQUITETURA:
- Entrada: 2 neurônios (x1, x2)
- Camada Oculta: 2 neurônios com ativação ReLU
- Saída: 1 neurônio com ativação sigmoide

DADOS DE TREINAMENTO (XOR):
(0,0) → 0
(0,1) → 1
(1,0) → 1
(1,1) → 0

INSTRUÇÕES:
1. Mostre os pesos INICIAIS (aleatórios)
2. Simule 3 épocas de treinamento
3. Para cada época, mostre:
   - Forward pass de UM exemplo
   - Cálculo do erro
   - Backward pass (como os pesos mudam)
4. Ao final, mostre os pesos TREINADOS
5. Teste com as 4 entradas do XOR

Seja DIDÁTICO e mostre os CÁLCULOS!
```

### **O que os alunos vão ver:**

✅ Pesos iniciais aleatórios  
✅ Forward propagation (cálculo camada por camada)  
✅ Erro calculado  
✅ Backpropagation (como pesos mudam)  
✅ Convergência gradual  
✅ XOR resolvido! 🎉

### **Tempo:** 10-15 minutos

---

## 💻 OPÇÃO 2: COMPARADOR PERCEPTRON vs MLP (Intermediário)

### **O que fazer:**

```
Você é um professor de Redes Neurais.

Vou te dar um problema e você vai COMPARAR lado a lado:
- Perceptron (1 camada)
- MLP (múltiplas camadas)

PROBLEMA: XOR
(0,0) → 0
(0,1) → 1
(1,0) → 1
(1,1) → 0

TAREFA:
1. PERCEPTRON:
   - Tente treinar um perceptron simples
   - Mostre que ele FALHA
   - Explique POR QUÊ falha (geometricamente)

2. MLP:
   - Treine um MLP com 1 camada oculta
   - Mostre que ele CONSEGUE
   - Explique POR QUÊ consegue

3. VISUALIZAÇÃO:
   - Desenhe em ASCII como cada rede "vê" o problema
   - Mostre as fronteiras de decisão

Seja visual e didático!
```

### **O que os alunos vão ver:**

✅ Perceptron tentando e falhando  
✅ Explicação geométrica (impossível traçar 1 linha)  
✅ MLP conseguindo  
✅ Visualização ASCII das fronteiras  
✅ Comparação direta  

### **Tempo:** 15-20 minutos

---

## 🎨 OPÇÃO 3: ARQUITETO DE MLP INTERATIVO (Avançado)

### **O que fazer:**

```
Você é um assistente de design de redes neurais.

Vou te dar um PROBLEMA e você vai me ajudar a projetar
a MELHOR arquitetura de MLP passo a passo.

PROBLEMA:
Classificar emails como SPAM (1) ou NÃO-SPAM (0)

FEATURES (5):
- Quantidade de palavras (0-1000)
- Quantidade de links (0-50)
- Tem anexo? (0 ou 1)
- Horário (0-23)
- Domínio conhecido? (0 ou 1)

MODO INTERATIVO:
1. Me faça perguntas sobre o problema
2. Sugira uma arquitetura
3. Explique cada escolha (nº camadas, neurônios, ativações)
4. Mostre um exemplo de forward pass
5. Estime complexidade (nº de pesos)

Seja didático e justifique suas escolhas!
```

### **O que os alunos vão ver:**

✅ IA fazendo perguntas relevantes  
✅ Sugestão de arquitetura justificada  
✅ Explicação de cada camada  
✅ Simulação de forward pass  
✅ Cálculo de complexidade  
✅ Insights sobre hiperparâmetros  

### **Tempo:** 20-30 minutos

---

## 🚀 OPÇÃO 4: DEBUGGER DE REDE NEURAL (Mais Prático)

### **O que fazer:**

```
Você é um debugger de redes neurais.

Vou te dar um MLP que NÃO ESTÁ APRENDENDO e você vai
diagnosticar o problema e sugerir soluções.

ARQUITETURA:
- Entrada: 10 neurônios
- Oculta 1: 1000 neurônios (sigmoide)
- Oculta 2: 1000 neurônios (sigmoide)
- Saída: 1 neurônio (sigmoide)

PROBLEMA:
Dataset: 1000 exemplos de classificação binária
Taxa de aprendizado: 0.0001
Épocas: 100

SINTOMAS:
- Acurácia de treino: 50% (não sai do lugar!)
- Loss não diminui
- Gradientes muito pequenos nas primeiras camadas

TAREFA:
1. Identifique o(s) problema(s)
2. Explique O QUE está acontecendo
3. Sugira 3 soluções específicas
4. Explique COMO cada solução resolve

Seja técnico mas didático!
```

### **O que os alunos vão ver:**

✅ Diagnóstico de problemas comuns (vanishing gradient)  
✅ Explicação técnica acessível  
✅ Soluções práticas (usar ReLU, etc.)  
✅ Raciocínio de um engenheiro de ML  
✅ Boas práticas  

### **Tempo:** 15-20 minutos

---

## 📋 ROTEIRO PARA A AULA

### **PREPARAÇÃO (5 min antes):**
1. Abra ChatGPT/Claude/Gemini em tela cheia
2. Projete na sala
3. Teste o prompt escolhido

### **DURANTE A AULA (após o BLOCO 3 - Backpropagation):**

**Você diz:**
> "Agora vamos ver tudo isso FUNCIONANDO na prática!
> Vou usar uma IA para simular um MLP resolvendo XOR.
> Prestem atenção nos cálculos!"

### **EXECUÇÃO:**
1. Cole o prompt (OPÇÃO 1 recomendada para primeira vez)
2. Leia em voz alta conforme a IA responde
3. **PAUSE** em momentos-chave:
   - "Viram? Os pesos iniciais são aleatórios!"
   - "Olha o forward pass calculando camada por camada!"
   - "Agora o erro volta (backward)!"
   - "Os pesos mudaram! Ficaram melhores!"

4. **INTERAJA** com a IA na frente deles:
   - "Agora mostre só a época 1 mais devagar"
   - "Explique por que o ReLU é melhor que sigmoide aqui"
   - "Teste com entrada (0,1) depois de treinar"

### **APÓS A DEMONSTRAÇÃO:**
> "Viram como funciona na prática?
> Agora vocês vão fazer! 
> Peguem seus celulares, abram ChatGPT/Claude/Gemini
> e testem um dos prompts!"

### **PRÁTICA INDIVIDUAL (10-15 min):**
- Alunos experimentam nos celulares/computadores
- Circule ajudando
- Incentive variações do prompt

---

## 🎓 VARIAÇÕES DE PROMPTS PARA ALUNOS

### **Para quem quer ver código:**
```
Implemente um MLP do zero em Python que resolve XOR.
Use apenas NumPy.
Comente cada linha explicando o que faz.
Mostre o treinamento epoch por epoch.
```

### **Para quem quer entender melhor backprop:**
```
Explique backpropagation como se eu tivesse 10 anos.
Use analogias do dia a dia.
Depois mostre matematicamente (passo a passo).
Use um exemplo numérico simples (2 inputs, 1 hidden, 1 output).
```

### **Para quem quer aplicação em Eng. Elétrica:**
```
Projete um MLP para detectar falhas em transformadores.

Inputs:
- Corrente (A)
- Tensão (V)
- Temperatura (°C)
- Vibração (Hz)

Outputs:
- Normal
- Sobrecarga
- Curto-circuito

Explique a arquitetura e justifique cada escolha.
```

---

## ✅ CHECKLIST PARA O PROFESSOR

Antes da aula:
- [ ] Escolher qual opção usar (recomendo OPÇÃO 1)
- [ ] Testar o prompt
- [ ] Verificar projetor/conexão
- [ ] Ter backup (print da resposta)

Durante:
- [ ] Explicar que é uma SIMULAÇÃO didática
- [ ] Pausar e comentar os cálculos
- [ ] Conectar com teoria da aula
- [ ] Permitir perguntas

Depois:
- [ ] Liberar para prática
- [ ] Circular ajudando
- [ ] Coletar insights dos alunos

---

## 💡 BENEFÍCIOS DESTA ATIVIDADE

✅ **Visual:** Veem os cálculos acontecendo  
✅ **Interativo:** Podem fazer perguntas pra IA  
✅ **Prático:** Hands-on com tecnologia real  
✅ **Motivador:** Usam IA para entender IA! 🤯  
✅ **Flexível:** Cada aluno explora no seu ritmo  
✅ **Moderno:** Mostra ferramentas que usarão na carreira  

---

## ⚠️ AVISOS IMPORTANTES

**DEIXE CLARO aos alunos:**

1. "A IA está SIMULANDO - os números são aproximados"
2. "É uma ferramenta DIDÁTICA, não substitui entender a teoria"
3. "Validem as respostas com o que vimos na aula"
4. "Se a IA errar algo, me avisem - vamos corrigir juntos"

---

## 🎯 RESULTADO ESPERADO

Após esta atividade, os alunos:
- ✅ Viram MLP funcionando "ao vivo"
- ✅ Entenderam melhor forward e backward pass
- ✅ Conectaram teoria com prática
- ✅ Ganharam confiança para implementar
- ✅ Se motivaram com IA! 🚀

---

## 📱 PARA COMPARTILHAR COM ALUNOS

**Copie e cole no Moodle/WhatsApp:**

```
🤖 ATIVIDADE EXTRA - MLP Interativo

Experimente os conceitos da Aula 6 na prática!

1. Abra ChatGPT, Claude ou Gemini
2. Cole um dos prompts do arquivo "Atividade_MLP_LLM.txt"
3. Interaja e explore!
4. Compartilhe insights no fórum

Sugestões de exploração:
• Mude a arquitetura (mais/menos neurônios)
• Teste outros problemas (AND, OR, NAND)
• Peça explicações mais detalhadas
• Gere código Python

Boa exploração! 🚀
```

---

**Arquivo preparado por:** Prof. Geovani  
**Disciplina:** Inteligência Artificial - Engenharia Elétrica  
**Aula:** 6 - Perceptron Multicamada (MLP)