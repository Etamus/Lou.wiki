2. LouFE.py (Frontend - A Caixa de Ferramentas Visual)
Principal Responsabilidade: Define a aparência de todos os componentes visuais.

Como Funciona:

Contém as classes para todas as janelas de diálogo customizadas (UserSettingsDialog, CreateServerDialog, ConfirmationDialog, InfoDialog, etc.).

Define todos os widgets especiais, como os balões de chat (ChatMessageWidget), os avatares (AvatarLabel), o campo de texto inteligente (ChatInput) e os separadores de data (DateSeparatorWidget).

Possui o UIMixin, que contém os métodos (create_chat_panel, etc.) que usam essas ferramentas para construir a estrutura principal da interface.

Armazena a folha de estilos (QSS) global do aplicativo no método load_stylesheet.

Interconexões: Fornece os "tijolos" visuais que são usados e manipulados por todos os outros módulos.