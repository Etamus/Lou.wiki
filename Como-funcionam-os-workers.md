LouMain.py
Principal Responsabilidade: O coração e ponto de partida do aplicativo.

Como Funciona:

Define a classe principal da janela, LouApp, que herda as funcionalidades de todos os outros módulos.

Inicializa todas as variáveis de estado centrais (dados de chat, memórias, perfis, timers, etc.).

Carrega os arquivos de dados essenciais na inicialização, como o chat_data.json e, o mais importante, o personality_prompt.json.

Contém a lógica de encerramento seguro (closeEvent) para garantir que todos os dados sejam salvos.

Gerencia a janela do Editor de Personalidade, sendo responsável por abri-la e por recarregar o modelo da IA em tempo real quando as alterações são salvas.

Interconexões: É o arquivo central que "monta" o quebra-cabeça, importando e unindo as peças de LouBE, LouFE, LouIAFE e LouEditor.

2. LouFE.py (Frontend - A Caixa de Ferramentas Visual)
Principal Responsabilidade: Define a aparência de todos os componentes visuais.

Como Funciona:

Contém as classes para todas as janelas de diálogo customizadas (UserSettingsDialog, CreateServerDialog, ConfirmationDialog, InfoDialog, etc.).

Define todos os widgets especiais, como os balões de chat (ChatMessageWidget), os avatares (AvatarLabel), o campo de texto inteligente (ChatInput) e os separadores de data (DateSeparatorWidget).

Possui o UIMixin, que contém os métodos (create_chat_panel, etc.) que usam essas ferramentas para construir a estrutura principal da interface.

Armazena a folha de estilos (QSS) global do aplicativo no método load_stylesheet.

Interconexões: Fornece os "tijolos" visuais que são usados e manipulados por todos os outros módulos.

3. LouBE.py (Backend - A Lógica do Aplicativo)
Principal Responsabilidade: Gerenciar os dados, o estado da aplicação e as ações do usuário. É o "gerente" do programa.

Como Funciona:

Contém o AppLogicMixin.

Gerenciamento de Dados: Lida com a leitura e a escrita de todos os arquivos .json (chat_data, memory_bank, style_bank).

Manipulação de Eventos: Contém as funções que são executadas quando você clica em botões (trocar de canal, enviar mensagem, abrir um diálogo, etc.), como on_message_sent e on_channel_button_clicked.

Geração de Contexto (get_history_with_memory_context): Esta é uma de suas funções mais críticas. Antes de cada resposta da IA, este método:

Limita o histórico do chat às últimas 20 mensagens para evitar que a IA aprenda "maus hábitos".

Coleta amostras da memória de longo e curto prazo.

Verifica a hora atual para injetar "Ordens de Alta Prioridade" (sobre a demora na resposta ou sobre o horário da madrugada).

Junta tudo isso para formar o contexto completo que a IA usará para pensar.

Interconexões: É a cola entre a interface (LouFE) e a lógica da IA (LouIAFE).

4. LouIAFE.py (Integração - O Diretor da IA)
Principal Responsabilidade: Orquestrar todo o fluxo de conversação com a IA, desde a construção do cérebro dela até a formatação final da resposta.

Como Funciona:

Contém o AIFeaturesMixin.

setup_gemini_model: Lê o personality_prompt.json e constrói a complexa system_instruction que define a personalidade e as regras da Lou.

handle_stream_finished: Implementa a arquitetura de "Atriz + Editor". Ele recebe o parágrafo de texto criativo da IA principal e, em vez de tentar formatá-lo sozinho, ele o entrega para o "Editor" (LouFormatter).

send_multiple_messages: Pega a lista de frases perfeitamente formatada e a exibe no chat, uma por uma, com um atraso de digitação natural.

Interconexões: É o maestro. Ele usa os workers de LouIABE e seus submódulos para falar com a API do Google e usa o LouFormatter para garantir que a resposta seja bonita.

Os Módulos Especialistas Isolados
5. LouIABE.py (Workers - Os Operários)
Principal Responsabilidade: Fornecer as classes base para os "trabalhadores" (workers) que executam tarefas de IA em segundo plano, sem travar a interface.

Como Funciona:

Contém a BaseWorker da qual todos os outros herdam.

Contém o GeminiWorker, o trabalhador principal que lida com a comunicação de streaming com a API para as respostas criativas da Lou.

Interconexões: É a fundação para os workers mais especializados.

6. LouContext.py (Aprendizado - O Analista)
Principal Responsabilidade: Aprender com a conversa.

Como Funciona:

Contém o ContextUpdateWorker.

Após cada conversa, ele é ativado para analisar o diálogo recente.

Seu prompt especializado o instrui a criar resumos para a memória de curto prazo e a extrair apenas os padrões de estilo do usuário, ignorando a fala da Lou.

Interconexões: É chamado por LouIAFE no final de cada ciclo de resposta.

7. LouProactive.py (Proatividade - O Iniciador)
Principal Responsabilidade: Fazer a Lou "puxar assunto" quando você está quieto.

Como Funciona:

Contém o ProactiveMessageWorker.

Seu prompt é focado em quebrar o silêncio, instruindo a IA a gerar um pensamento novo e completo, proibindo frases vagas como "Pai, pensando aqui...".

Possui a lógica de "autocorreção": se a IA gerar uma frase ruim, ele pede para ela tentar de novo.

Interconexões: É chamado por LouIAFE quando o timer de inatividade dispara.

8. LouFormatter.py (Formatação - O Editor de Texto)
Principal Responsabilidade: Garantir que a separação de frases seja sempre perfeita e natural.

Como Funciona:

Contém a função sanitize_and_split_response.

Esta é uma função puramente de código, não usa IA.

Ela recebe o parágrafo da Lou "Atriz" e o processa com uma série de regras: limpa pontuação indesejada, separa GIFs do texto, e usa uma lógica inteligente baseada em quebras de linha (\n) e letras maiúsculas para dividir o texto em múltiplos balões de chat de forma gramaticalmente correta.

Interconexões: É chamado por LouIAFE como a etapa final de processamento antes de exibir a resposta da Lou.

9. LouEditor.py (Customização - O Painel de Controle)
Principal Responsabilidade: Fornecer uma interface gráfica para você editar a personalidade da Lou.

Como Funciona:

Contém a classe PersonalityEditorWindow.

Lê o personality_prompt.json e constrói dinamicamente uma interface com um menu vertical e painéis de edição.

Permite salvar as alterações, que são gravadas de volta no arquivo JSON.

Possui a funcionalidade de criar e carregar backups de diferentes personalidades.

Interconexões: É chamado por LouMain e, ao salvar, emite um sinal que faz o LouMain recarregar o modelo da IA com a nova personalidade em tempo real.