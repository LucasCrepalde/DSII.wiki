# Enunciado

- Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.
- Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.
- Descreva como os padrões foram aplicados e o motivo de sua utilização.

### Controller 

Objeto: ControllerChamado 

Padrão aplicado: Controller 

Motivo: O ControllerChamado centraliza a coordenação da criação de chamados, recebendo a solicitação da interface de usuário (InterfaceDeChat). Ele encapsula a lógica de orquestração das demais tarefas, promovendo baixa acoplamento da UI com a lógica de negócio. 

 

### Creator 

Objeto: ControllerChamado cria Chamado 

Padrão aplicado: Creator 

Motivo: ControllerChamado possui os dados necessários para criar uma instância de Chamado (como a mensagem e o cliente). Assim, é o candidato ideal para instanciar esse objeto. 

 

### Information Expert 

Objeto: ServiceValidacao 

Padrão aplicado: Information Expert 

Motivo: A validação da mensagem deve ser responsabilidade de quem tem o conhecimento necessário. O ServiceValidacao concentra as regras de negócio de verificação de mensagens. 

 

### Low Coupling 

Objetos: Todos os envolvidos 

Padrão aplicado: Low Coupling 

Motivo: Cada objeto tem responsabilidades bem definidas e isoladas, minimizando dependências diretas entre componentes (por exemplo, a interface de chat não interage diretamente com o repositório ou entidade de domínio). 

 

### High Cohesion 

Objetos: ControllerChamado, ServiceValidacao 

Padrão aplicado: High Cohesion 

Motivo: As classes fazem apenas o que está diretamente ligado ao seu papel. O controlador coordena, o serviço valida e o repositório salva. 

# Diagrama
![Diagrama UML](https://www.plantuml.com/plantuml/uml/bPAzQiKm38Nt-nGURw7t1JgK2vawT6cXkr2KLc1RHLBy_BL9cb3o0nsCXJZdyn7otHpKnnH3k5pQwI9JTWgtv_1IRnq0gVi23q-1Sc7GLye6dvIkQIuUVgr_z0tGINQL64bh9q4l5PAbm0Rn671wTc5jh8ttJbeOwGCYzu3GSANLPw4sdjj1C2KRezTwbPvbMOse3FhVKTxeMunTb6NkMaKPn59PE7KMmfxuQ0mRaSpEikziDelpm0WwR_ywKTO4Tyfz-oG_)
