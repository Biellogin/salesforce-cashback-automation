# Automação de Programa de Fidelidade (Cashback) - Salesforce 🚀

## 📝 O Desafio
Eliminar o processo manual de criação de créditos de fidelidade. O objetivo foi garantir que, toda vez que uma venda fosse fechada no sistema, um registro de cashback fosse gerado instantaneamente para o cliente correto, garantindo integridade de dados e eficiência operacional.

## 🛠️ A Solução
Desenvolvi um **Record-Triggered Flow** (Fluxo acionado por registro) no Salesforce que monitora o objeto de Oportunidades.

**Lógica Aplicada:**
* **Gatilho:** Alteração de status para `Closed Won` (Fechado e Ganho).
* **Processamento:** Busca automática do ID da Conta vinculada e do Valor da venda.
* **Ação:** Inserção de registro no objeto customizado `Transação de Fidelidade`.

### Desenho da Lógica (Backend)
![Fluxo de Automação](./fluxo.png)

### Resultado no Sistema (Frontend)
O registro abaixo foi criado automaticamente após o gatilho da venda:
![Registro Gerado](./resultado.png)

## 💡 Destaque Técnico
Neste projeto, utilizei variáveis dinâmicas de registro (`{!$Record.AccountId}`) para garantir o relacionamento correto entre os objetos e o tipo de dado numérico para o campo de valor, assegurando que a automação seja escalável e livre de erros de compatibilidade.

---
**Tecnologias:** Salesforce, Flow Builder, Gestão de CRM, ADS.
