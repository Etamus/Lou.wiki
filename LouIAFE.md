LouIAFE.py (Integração - O Diretor da IA)
Principal Responsabilidade: Orquestrar todo o fluxo de conversação com a IA, desde a construção do cérebro dela até a formatação final da resposta.

Como Funciona:

Contém o AIFeaturesMixin.

setup_gemini_model: Lê o personality_prompt.json e constrói a complexa system_instruction que define a personalidade e as regras da Lou.

handle_stream_finished: Implementa a arquitetura de "Atriz + Editor". Ele recebe o parágrafo de texto criativo da IA principal e, em vez de tentar formatá-lo sozinho, ele o entrega para o "Editor" (LouFormatter).

send_multiple_messages: Pega a lista de frases perfeitamente formatada e a exibe no chat, uma por uma, com um atraso de digitação natural.

Interconexões: É o maestro. Ele usa os workers de LouIABE e seus submódulos para falar com a API do Google e usa o LouFormatter para garantir que a resposta seja bonita.