# Atividade em Grupo: Questões para Responder

## 1. Quem são os atores envolvidos no software?
- **Operador de Telemarketing:** Realiza as ligações, registra os resultados e interage com os clientes.
- **Supervisor:** Acompanha o desempenho dos operadores, monitora campanhas, gera relatórios e gerencia a produtividade da equipe.
- **Administrador:** Responsável pela gestão geral do sistema, incluindo a criação e gerenciamento de usuários, campanhas e relatórios.
- **Cliente:** Pessoa que recebe as ligações dos operadores de telemarketing.
- **Sistema de Banco de Dados:** Armazena os registros de ligações, dados dos operadores, clientes, campanhas e relatórios.

---

## 2. Quais casos de uso foram identificados?
- **Cadastro de Usuários (Operadores, Supervisores e Administradores):** Permite que o sistema registre os usuários com diferentes permissões.
- **Cadastro de Campanhas:** Permite que campanhas de telemarketing sejam criadas, associadas aos operadores e definidas com metas.
- **Registro de Ligações:** Permite que os operadores registrem as ligações realizadas, incluindo o resultado de cada contato.
- **Geração de Relatórios de Desempenho:** Gera relatórios detalhados sobre o desempenho de operadores, equipes e campanhas.
- **Notificação de Baixa Produtividade:** Notifica os supervisores quando a produtividade de um operador está abaixo da meta definida.
- **Busca de Clientes e Histórico de Interações:** Permite que operadores e supervisores consultem dados e interações anteriores com os clientes.
- **Feedback e Observações sobre Ligações:** Registra feedbacks e observações após cada ligação realizada.
- **Geração de Gráficos de Progresso de Campanha:** Permite gerar gráficos e visualizar o progresso das campanhas em tempo real.

---

## 3. Descreva o fluxo principal do caso de uso "Registrar Ligação".
1. **Início:** O operador acessa o sistema e seleciona a opção de registrar uma nova ligação.
2. **Identificação do Cliente:** O operador busca o cliente na base de dados ou registra um novo cliente, caso necessário.
3. **Registro da Ligação:** O operador insere os detalhes da ligação, como data, duração, e resultado (sucesso, recusado, não atendeu, etc.).
4. **Feedback e Observações:** O operador pode adicionar um feedback ou observação sobre a interação, como pontos positivos ou negativos.
5. **Salvar e Atualizar Banco de Dados:** O sistema salva os dados da ligação no banco de dados, atualizando o histórico do cliente e o desempenho do operador.
6. **Notificação de Supervisor (se necessário):** Caso o operador tenha um baixo desempenho ou a ligação tenha um resultado negativo (por exemplo, recusada), uma notificação é enviada ao supervisor.
7. **Fim:** O operador registra a próxima ligação ou encerra a sessão.

---

## 4. Quais são os requisitos funcionais e não-funcionais mais críticos?

### Funcionais:
- **Cadastro de Usuários:** O sistema deve permitir o cadastro de operadores, supervisores e administradores.
- **Cadastro e Gerenciamento de Campanhas:** O sistema deve permitir a criação e o gerenciamento de campanhas de vendas.
- **Registro de Ligações:** O sistema deve registrar cada ligação realizada, incluindo dados do operador, cliente e resultado da chamada.
- **Geração de Relatórios de Desempenho:** O sistema deve gerar relatórios sobre o desempenho individual de operadores, equipes e campanhas.
- **Notificação de Baixa Produtividade:** O sistema deve notificar os supervisores quando um operador atingir um baixo nível de produtividade.
- **Busca e Histórico de Clientes:** O sistema deve permitir buscar clientes e acessar o histórico de interações com eles.
- **Feedback sobre Ligações:** O sistema deve permitir o registro de feedbacks sobre as ligações realizadas.

### Não-funcionais:
- **Acessibilidade via Navegador Web:** O sistema deve ser acessível por meio de navegadores modernos (Chrome, Firefox, Safari, etc.).
- **Interface Responsiva:** A interface deve se ajustar automaticamente a diferentes dispositivos (desktop, tablet, celular).
- **Armazenamento de Dados:** Os dados devem ser armazenados em um banco de dados relacional (como MySQL ou PostgreSQL).
- **Tempo de Resposta Rápido:** O tempo de resposta para a geração de relatórios deve ser inferior a 5 segundos.
- **Segurança dos Dados de Clientes:** Os dados pessoais dos clientes devem ser criptografados para garantir sua privacidade.
- **Alta Disponibilidade:** O sistema deve estar disponível 99,9% do tempo, com backup diário de dados.

---

## 5. Quais classes (conceitos) foram identificadas no projeto em questão?
- **Usuário:** Representa os operadores, supervisores e administradores, com atributos como nome, login, cargo, e permissões.
- **Campanha:** Representa as campanhas de telemarketing, com dados como nome da campanha, data de início, metas e operadores associados.
- **Ligação:** Representa as ligações realizadas, incluindo operador, cliente, resultado da ligação e feedback.
- **Relatório de Desempenho:** Representa o desempenho individual de operadores ou equipes, com métricas como número de ligações realizadas, taxa de sucesso e feedbacks.
- **Cliente:** Representa os clientes contatados pelos operadores, com informações como nome, telefone, histórico de interações e status.
- **Supervisor:** Representa o supervisor responsável por monitorar a produtividade dos operadores e gerenciar a equipe.
- **Administrador:** Representa o administrador do sistema, com permissões para criar usuários, campanhas e gerar relatórios.

---

## 6. Quais desafios o grupo acredita que surgirão durante o desenvolvimento desse projeto?
- **Escalabilidade:** O sistema precisará lidar com um grande número de registros de ligações e interações de clientes, especialmente se a empresa crescer rapidamente.
- **Gerenciamento de Produtividade em Tempo Real:** Criar um sistema de monitoramento e notificação de produtividade eficiente, que funcione bem para equipes grandes.
- **Integração com Outros Sistemas:** Pode ser necessário integrar o CRM com outros sistemas de gestão de clientes ou ferramentas de comunicação de telemarketing.
- **Segurança dos Dados:** Garantir que os dados dos clientes sejam protegidos adequadamente, especialmente considerando a necessidade de criptografia.
- **Desempenho em Relatórios:** Gerar relatórios em tempo real para grandes volumes de dados, mantendo o desempenho e a integridade do sistema.

---

## 7. Como garantir que o sistema atenda às expectativas dos usuários finais?
- **Entrevistas e Pesquisa de Requisitos:** Realizar pesquisas e entrevistas com operadores, supervisores e administradores para entender suas necessidades.
- **Testes de Usabilidade:** Conduzir testes de usabilidade para garantir que a interface seja intuitiva e fácil de usar.
- **Feedback Contínuo:** Implementar um sistema de feedback contínuo, onde os usuários possam sugerir melhorias ou reportar problemas.
- **Prototipagem e MVP:** Criar protótipos iniciais ou uma versão mínima viável (MVP) para que os usuários possam testar e dar feedback antes do desenvolvimento completo.
- **Treinamento para Usuários:** Fornecer treinamento adequado para os usuários finais, garantindo que eles saibam como usar o sistema de forma eficiente.

---

## 8. Quais tecnologias você sugeriria para o desenvolvimento do sistema?
- **Frontend:**
  - **React** ou **Vue.js:** Para construir uma interface de usuário interativa e reativa.
  - **HTML5, CSS3 e JavaScript:** Para criar as páginas e interatividade do sistema.
  
- **Backend:**
  - **Node.js** com **Express.js:** Para criar a lógica do servidor e APIs RESTful.
  - **Python (Django/Flask):** Como alternativa para backend, se a equipe preferir trabalhar com Python.

- **Banco de Dados:**
  - **MySQL** ou **PostgreSQL:** Bancos de dados relacionais para armazenar informações de usuários, campanhas, clientes e registros de ligações.

- **Autenticação:**
  - **JWT (JSON Web Tokens)** ou **OAuth2.0:** Para a autenticação e segurança dos usuários.

- **Notificações:**
  - **Firebase Cloud Messaging** ou **Push.js:** Para enviar notificações em tempo real para os supervisores.

- **Hospedagem e Deploy:**
  - **AWS** ou **DigitalOcean:** Para hospedar o backend e o banco de dados.

- **Controle de versão:**
  - **Git** e **GitHub:** Para versionamento e colaboração no código.

