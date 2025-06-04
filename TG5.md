
![image](https://github.com/user-attachments/assets/09f1eab0-33aa-45e4-8696-15cc0f675d34)

O componente Cliente abre chamados e envia mensagens, consumindo os serviços dos componentes Chamado e Mensagem. O Atendente gerencia os chamados, cria templates e também envia mensagens, consumindo as funcionalidades de Chamado, Template e Mensagem. O componente Chamado contém mensagens, é direcionado para o Suporte Técnico e está associado a uma Caixa de Entrada, demonstrando suas dependências com esses componentes. O Administrador cria as caixas de entrada, conectando-se diretamente ao componente CaixaEntrada. Essas conexões refletem a relação funcional entre os módulos do sistema, indicando quais componentes fornecem ou consomem serviços uns dos outros.

Cliente: Depende do banco para armazenar e recuperar seus dados e histórico.
Atendente: Depende do banco para armazenar seus dados e ações realizadas.
CaixaEntrada: Depende do banco para armazenar e organizar as mensagens recebidas.