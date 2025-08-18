LouIABE.py (Workers - Os Operários)
Principal Responsabilidade: Fornecer as classes base para os "trabalhadores" (workers) que executam tarefas de IA em segundo plano, sem travar a interface.

Como Funciona:

Contém a BaseWorker da qual todos os outros herdam.

Contém o GeminiWorker, o trabalhador principal que lida com a comunicação de streaming com a API para as respostas criativas da Lou.

Interconexões: É a fundação para os workers mais especializados.