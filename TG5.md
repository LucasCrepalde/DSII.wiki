
![image](https://github.com/user-attachments/assets/ebd4db16-e571-465e-ad84-7bc20a3bb9e4)


* **ClientApp (Aplicação Cliente):**
    * **Responsabilidades:** Interface gráfica com o usuário (`Cliente`, `Atendente`, `SuporteTecnico`, `Administrador`). Permite o envio de mensagens, visualização e gerenciamento de chamados, criação de templates, etc. Interage com o backend através do `APIGateway`.
    * **Conteúdo (Exemplos):** `InterfaceChat`, telas de login, dashboards, formulários de chamados.

* **APIGateway (Gateway de API):**
    * **Responsabilidades:** Ponto único de entrada para todas as requisições do `ClientApp`. Autentica e autoriza requisições, e as encaminha para os `BusinessLogicServices` apropriados. Pode realizar transformações de dados e logging básico.
    * **Conteúdo (Exemplos):** `ControllerChamado`, endpoints REST/GraphQL.

* **BusinessLogicServices (Serviços de Lógica de Negócio):**
    * **Responsabilidades:** Implementa as regras de negócio centrais do sistema. Orquestra operações, realiza validações complexas (`ServiceValidacao`), gerencia o ciclo de vida de entidades como `Chamado`, `Mensagem`, `Template`, `Caixa de Entrada`, e lida com a lógica específica de cada papel de usuário.
    * **Conteúdo (Exemplos):** `ServiceValidacao`, `ChamadoService`, `MensagemService`, `UsuarioService`.

* **DataAccessLayer (Camada de Acesso a Dados):**
    * **Responsabilidades:** Abstrai e gerencia todas as interações com o `Database`. Fornece métodos para operações CRUD (Criar, Ler, Atualizar, Deletar) sobre as entidades do sistema.
    * **Conteúdo (Exemplos):** `RepositorioChamados`, `RepositorioMensagens`, `RepositorioClientes`.

* **Database (Banco de Dados):**
    * **Responsabilidades:** Armazena de forma persistente todos os dados da aplicação, como informações de usuários, chamados, mensagens, templates e caixas de entrada.
    * **Conteúdo (Exemplos):** Tabelas/coleções para `Chamado`, `Mensagem`, `Cliente`, `Atendente`, etc.

#### 4. Interações e Justificativas das Conexões

* **ClientApp ↔ APIGateway:**
    * **Interação:** O `ClientApp` envia requisições HTTP/S (ou similar) para o `APIGateway` e recebe respostas.
    * **Justificativa:** Permite desacoplar a interface do usuário da lógica de backend, facilitando o desenvolvimento e a evolução independentes de ambas as partes. O `APIGateway` atua como uma fachada para os serviços internos.

* **APIGateway → BusinessLogicServices:**
    * **Interação:** O `APIGateway` invoca métodos nos `BusinessLogicServices` para executar as ações solicitadas pelo usuário.
    * **Justificativa:** Mantém o `APIGateway` focado em questões de comunicação e roteamento, delegando a lógica de negócio para um componente especializado. Isso melhora a organização e a testabilidade do código.

* **BusinessLogicServices → DataAccessLayer:**
    * **Interação:** Os `BusinessLogicServices` utilizam o `DataAccessLayer` para buscar ou salvar dados no `Database`.
    * **Justificativa:** Separa as regras de negócio da forma como os dados são armazenados e recuperados, permitindo que a tecnologia de banco de dados seja alterada com menor impacto no restante do sistema (Princípio da Inversão de Dependência).

* **DataAccessLayer ↔ Database:**
    * **Interação:** O `DataAccessLayer` executa comandos SQL ou utiliza um ORM para interagir diretamente com o `Database`.
    * **Justificativa:** Esta é a camada responsável pela comunicação direta com o sistema de armazenamento, traduzindo as necessidades de dados da aplicação em operações concretas no banco.
