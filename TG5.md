
![image](https://github.com/user-attachments/assets/8fee1fef-49e2-41df-ba96-deae79b4480f)

O sistema é dividido em cinco partes principais que se conectam para funcionar de forma organizada. A ClientApp é a aplicação que o usuário acessa, com telas de login, chat, dashboard e formulários. Ela permite ações como enviar mensagens e gerenciar chamados, e se comunica com o APIGateway por meio de requisições.

O APIGateway recebe essas requisições, verifica se o usuário tem permissão e repassa para os serviços responsáveis. Ele não executa lógica de negócio, apenas encaminha e organiza o tráfego entre a interface e os serviços internos.

Os BusinessLogicServices executam as regras do sistema, como validações, criação de chamados, mensagens e controle de usuários. Eles usam a camada de acesso a dados (DataAccessLayer) para buscar ou salvar informações.

A DataAccessLayer é responsável por lidar com o banco de dados. Ela oferece métodos prontos para manipular os dados, escondendo os detalhes técnicos da interação com o armazenamento.

o Database armazena todas as informações do sistema de forma persistente, como usuários, mensagens, chamados e templates.

Obs: Professor, infelizmente o platinum nao deixa colocar o simbolo de dependencia corretamente, mas considere ele para as linhas que não estao entrando em contato com o circulo, muito obrigado !



