![image](https://github.com/user-attachments/assets/4dbb782c-2f79-486a-bb44-4a70134f16d2)
Cliente → IEnvioMensagem

Motivo: O cliente (ator externo) precisa enviar mensagens para iniciar ou responder a chamados

Responsabilidade: Envio das informações do problema/solicitação

IExibicaoChat → Cliente

Motivo: O sistema precisa mostrar o histórico de mensagens e status do chamado

Responsabilidade: Feedback visual para o usuário

InterfaceChat .. IEnvioMensagem/IExibicaoChat

Motivo: A interface do chat implementa estas interfaces para comunicação bidirecional

Responsabilidade: Transformar interações do usuário em chamadas de sistema

ifaceChamadoOps )-- Controller

Motivo: O controller fornece as operações de chamado para outros componentes

Responsabilidade: Expor a API de gerenciamento de chamados

ifaceChamadoOps → ifaceValidacao

Motivo: O controller delega validações para o service especializado

Responsabilidade: Garantir integridade dos dados antes do processamento

ifaceChamadoOps → ifacePersistencia

Motivo: O controller precisa persistir os chamados após processamento

Responsabilidade: Armazenamento e recuperação de dados

ifacePersistencia → Chamado

Motivo: O repository manipula a entidade Chamado para persistência

Responsabilidade: Converter objetos em registros de banco de dados

ifaceChamadoOps → ifaceIntegracao

Motivo: O controller pode precisar sincronizar chamados com sistemas externos

Responsabilidade: Manter consistência entre sistemas

Service .. ifaceValidacao

Motivo: O service implementa contratos de validação específicos

Responsabilidade: Centralizar regras de validação complexas

Repository .. ifacePersistencia

Motivo: O repository implementa operações de CRUD padronizadas

Responsabilidade: Abstrair o acesso ao banco de dados

GestaoTarefas .. ifaceIntegracao

Motivo: O sistema externo implementa o contrato de integração

Responsabilidade: Permitir interoperabilidade entre sistemas

Fluxo de Dependências Justificado:

As setas seguem o princípio de dependência em arquitetura limpa: componentes de nível mais alto (como Controller) dependem de abstrações (interfaces), enquanto detalhes de implementação (como Repository) estão em níveis mais baixos.

A direção das dependências foi planejada para:

Minimizar acoplamento

Maximizar coesão

Permitir substituição de implementações

Facilitar testes unitários