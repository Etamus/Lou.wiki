LouProactive.py (Proatividade - O Iniciador)
Principal Responsabilidade: Fazer a Lou "puxar assunto" quando você está quieto.

Como Funciona:

Contém o ProactiveMessageWorker.

Seu prompt é focado em quebrar o silêncio, instruindo a IA a gerar um pensamento novo e completo, proibindo frases vagas como "Pai, pensando aqui...".

Possui a lógica de "autocorreção": se a IA gerar uma frase ruim, ele pede para ela tentar de novo.

Interconexões: É chamado por LouIAFE quando o timer de inatividade dispara.