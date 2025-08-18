Este espaço documenta os principais módulos do aplicativo **Lou**, detalhando responsabilidades, funcionamento e interconexões.

---

## 1. LouMain.py
**Principal Responsabilidade:** O coração e ponto de partida do aplicativo.

**Como Funciona:**
- Define a classe principal da janela, `LouApp`, que herda as funcionalidades de todos os outros módulos.  
- Inicializa todas as variáveis de estado centrais (dados de chat, memórias, perfis, timers, etc.).  
- Carrega os arquivos de dados essenciais na inicialização, como `chat_data.json` e, o mais importante, o `personality_prompt.json`.  
- Contém a lógica de encerramento seguro (`closeEvent`) para garantir que todos os dados sejam salvos.  
- Gerencia a janela do Editor de Personalidade, sendo responsável por abri-la e por recarregar o modelo da IA em tempo real quando as alterações são salvas.  

**Interconexões:** É o arquivo central que "monta" o quebra-cabeça, importando e unindo as peças de LouBE, LouFE, LouIAFE e LouEditor.

---

## 2. LouFE.py (Frontend - A Caixa de Ferramentas Visual)
**Principal Responsabilidade:** Define a aparência de todos os componentes visuais.

**Como Funciona:**
- Contém as classes para todas as janelas de diálogo customizadas (`UserSettingsDialog`, `CreateServerDialog`, `ConfirmationDialog`, `InfoDialog`, etc.).  
- Define todos os widgets especiais, como os balões de chat (`ChatMessageWidget`), os avatares (`AvatarLabel`), o campo de texto inteligente (`ChatInput`) e os separadores de data (`DateSeparatorWidget`).  
- Possui o `UIMixin`, que contém os métodos (`create_chat_panel`, etc.) que usam essas ferramentas para construir a estrutura principal da interface.  
- Armazena a folha de estilos (QSS) global do aplicativo no método `load_stylesheet`.  

**Interconexões:** Fornece os "tijolos" visuais que são usados e manipulados por todos os outros módulos.

---

## 3. LouBE.py (Backend - A Lógica do Aplicativo)
**Principal Responsabilidade:** Gerenciar os dados, o estado da aplicação e as ações do usuário. É o "gerente" do programa.

**Como Funciona:**
- Contém o `AppLogicMixin`.  
- **Gerenciamento de Dados:** Lida com a leitura e a escrita de todos os arquivos `.json` (`chat_data`, `memory_bank`, `style_bank`).  
- **Manipulação de Eventos:** Contém funções executadas quando você clica em botões (trocar de canal, enviar mensagem, abrir um diálogo, etc.), como `on_message_sent` e `on_channel_button_clicked`.  
- **Geração de Contexto (`get_history_with_memory_context`):**  
  - Limita o histórico do chat às últimas 20 mensagens.  
  - Coleta amostras da memória de longo e curto prazo.  
  - Verifica a hora atual para injetar "Ordens de Alta Prioridade".  
  - Junta tudo para formar o contexto completo que a IA usará para pensar.

**Interconexões:** É a cola entre a interface (`LouFE`) e a lógica da IA (`LouIAFE`).

---

## 4. LouIAFE.py (Integração - O Diretor da IA)
**Principal Responsabilidade:** Orquestrar todo o fluxo de conversação com a IA, desde a construção do cérebro dela até a formatação final da resposta.

**Como Funciona:**
- Contém o `AIFeaturesMixin`.  
- `setup_gemini_model`: Lê o `personality_prompt.json` e constrói a complexa `system_instruction` que define a personalidade e as regras da Lou.  
- `handle_stream_finished`: Implementa a arquitetura de "Atriz + Editor". Recebe o parágrafo de texto criativo da IA principal e entrega para o "Editor" (`LouFormatter`).  
- `send_multiple_messages`: Pega a lista de frases formatadas e as exibe no chat, uma por uma, com atraso de digitação natural.  

**Interconexões:** É o maestro. Usa os workers de `LouIABE` e submódulos para falar com a API do Google e usa o `LouFormatter` para garantir que a resposta seja bonita.

---

## 5. LouIABE.py (Workers - Os Operários)
**Principal Responsabilidade:** Fornecer as classes base para os "trabalhadores" (workers) que executam tarefas de IA em segundo plano, sem travar a interface.

**Como Funciona:**
- Contém a `BaseWorker` da qual todos os outros herdam.  
- Contém o `GeminiWorker`, que lida com a comunicação de streaming com a API para respostas criativas da Lou.  

**Interconexões:** É a fundação para os workers mais especializados.

---

## 6. LouContext.py (Aprendizado - O Analista)
**Principal Responsabilidade:** Aprender com a conversa.

**Como Funciona:**
- Contém o `ContextUpdateWorker`.  
- Após cada conversa, é ativado para analisar o diálogo recente.  
- Seu prompt especializado instrui criar resumos para a memória de curto prazo e extrair apenas os padrões de estilo do usuário, ignorando a fala da Lou.  

**Interconexões:** Chamado por `LouIAFE` no final de cada ciclo de resposta.

---

## 7. LouProactive.py (Proatividade - O Iniciador)
**Principal Responsabilidade:** Fazer a Lou "puxar assunto" quando você está quieto.

**Como Funciona:**
- Contém o `ProactiveMessageWorker`.  
- Prompt focado em quebrar o silêncio, gerando pensamentos completos e proibindo frases vagas.  
- Possui lógica de "autocorreção": se a IA gerar uma frase ruim, tenta de novo.  

**Interconexões:** Chamado por `LouIAFE` quando o timer de inatividade dispara.

---

## 8. LouFormatter.py (Formatação - O Editor de Texto)
**Principal Responsabilidade:** Garantir que a separação de frases seja sempre perfeita e natural.

**Como Funciona:**
- Contém a função `sanitize_and_split_response`.  
- Não usa IA, processa o parágrafo da Lou "Atriz" com regras: limpa pontuação, separa GIFs do texto, divide texto em balões de chat gramaticalmente corretos.  

**Interconexões:** Chamado por `LouIAFE` como etapa final antes de exibir a resposta.

---

## 9. LouEditor.py (Customização - O Painel de Controle)
**Principal Responsabilidade:** Fornecer uma interface gráfica para editar a personalidade da Lou.

**Como Funciona:**
- Contém a classe `PersonalityEditorWindow`.  
- Lê o `personality_prompt.json` e constrói dinamicamente a interface com menu vertical e painéis de edição.  
- Permite salvar alterações no JSON e criar/carregar backups de personalidades.  

**Interconexões:** Chamado por `LouMain`. Ao salvar, emite sinal que faz o LouMain recarregar o modelo da IA em tempo real.
