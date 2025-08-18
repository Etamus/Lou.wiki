LouFormatter.py (Formatação - O Editor de Texto)
Principal Responsabilidade: Garantir que a separação de frases seja sempre perfeita e natural.

Como Funciona:

Contém a função sanitize_and_split_response.

Esta é uma função puramente de código, não usa IA.

Ela recebe o parágrafo da Lou "Atriz" e o processa com uma série de regras: limpa pontuação indesejada, separa GIFs do texto, e usa uma lógica inteligente baseada em quebras de linha (\n) e letras maiúsculas para dividir o texto em múltiplos balões de chat de forma gramaticalmente correta.

Interconexões: É chamado por LouIAFE como a etapa final de processamento antes de exibir a resposta da Lou.