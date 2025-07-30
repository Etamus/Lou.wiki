# Última Atualização

# 🧠 Ciclo de Aprendizagem e Adaptação

---

## 🔄 Visão Geral do Ciclo

O processo acontece em **4 etapas** principais:

---

### 1. O Gatilho (a cada 5 mensagens)

- Toda vez que você envia uma mensagem, a função `on_message_sent` (em `LouBE.py`) incrementa `self.user_message_count`.
- Quando esse contador chega a **5**, o "cérebro de estilo" é ativado.

---

### 2. A Análise (o aprendizado)

- O `StyleExtractorWorker` (em `LouIABE.py`) é iniciado.
- Ele coleta as **últimas 15 mensagens** da conversa.
- Envia essas mensagens para a IA com a seguinte instrução:

  > "Analise o estilo de 'Mateus' e me dê uma lista de gírias, abreviações, etc."

---

### 3. O Salvamento (a escrita na "cola")

- A IA responde com algo como:

  ```json
  ["usa 'pprt'", "abrevia 'você' para 'vc'"]
