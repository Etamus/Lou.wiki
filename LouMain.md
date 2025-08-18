1. LouMain.py
Principal Responsabilidade: O coração e ponto de partida do aplicativo.

Como Funciona:

Define a classe principal da janela, LouApp, que herda as funcionalidades de todos os outros módulos.

Inicializa todas as variáveis de estado centrais (dados de chat, memórias, perfis, timers, etc.).

Carrega os arquivos de dados essenciais na inicialização, como o chat_data.json e, o mais importante, o personality_prompt.json.

Contém a lógica de encerramento seguro (closeEvent) para garantir que todos os dados sejam salvos.

Gerencia a janela do Editor de Personalidade, sendo responsável por abri-la e por recarregar o modelo da IA em tempo real quando as alterações são salvas.

Interconexões: É o arquivo central que "monta" o quebra-cabeça, importando e unindo as peças de LouBE, LouFE, LouIAFE e LouEditor.