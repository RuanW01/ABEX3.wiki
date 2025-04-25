# 1. Introdução

## 1.1 Título do Projeto
Plataforma de Troca de Livros Comunitária

## 1.2 Integrantes da Equipe
- Rafael Lucas Rockenbach
- João Wictor Decarli
- Bernardo Dal Piva Bernardi

## 1.3 Demandante
Comunidade de Leitores e Bibliotecas Locais

## 1.4 Descrição do Projeto
O projeto visa criar uma plataforma interativa de troca de livros, que seja acessível, dinâmica e agradável para os usuários. Através desta plataforma, os leitores poderão realizar trocas de livros, participar de clubes de leitura, e engajar-se com outras pessoas que compartilham o mesmo interesse por literatura. A plataforma também permitirá a personalização da experiência de troca e a criação de eventos de leitura e discussão, com foco em promover o amor pela leitura e a interação comunitária.

## 1.5 Motivação para realização do Projeto
A motivação central do projeto é promover o acesso à leitura de maneira inclusiva e interativa, facilitando a troca de livros e a troca de ideias entre leitores. A diversidade de títulos e a qualidade da troca são questões essenciais que precisam ser atendidas para garantir que os leitores se sintam motivados a participar. Além disso, o projeto visa melhorar o estado de conservação dos livros compartilhados e criar um ambiente literário estimulante e envolvente para todos os públicos.

## 1.6 Objetivo do Projeto
O objetivo principal do projeto é desenvolver uma plataforma online que facilite a troca de livros entre usuários, proporcionando funcionalidades como recomendação personalizada, clubes de leitura, e eventos interativos. A plataforma também deve garantir a qualidade dos livros compartilhados e oferecer recursos para diferentes tipos de leitores, como acadêmicos, jovens leitores, e colecionadores.

---

# 2. Engenharia de Requisitos

## 2.1 Requisitos Funcionais
- Permitir aos usuários cadastrar e listar livros disponíveis para troca.
- Facilitar a busca e recomendação de livros baseados nas preferências e histórico do usuário.
- Criar clubes de leitura e eventos de discussão para incentivar a troca de ideias e interação entre os leitores.
- Oferecer funcionalidade de avaliação dos livros, permitindo feedback sobre o estado de conservação e a qualidade do conteúdo.
- Implementar um sistema de mensagens para que os usuários possam interagir diretamente sobre as trocas.
- Criar uma seção para recursos interativos, como resumos e análises de livros.
- Permitir a criação de listas personalizadas de livros desejados, facilitando o processo de troca.

## 2.2 Requisitos Não-Funcionais e Requisitos de Qualidade
- **Desempenho:** A plataforma deve ter tempo de resposta rápido, com buscas eficientes por livros e usuários.
- **Usabilidade:** A interface deve ser intuitiva e acessível para leitores de todas as idades, com design simples e interativo.
- **Confiabilidade:** O sistema deve garantir a segurança e integridade das trocas de livros, com baixa taxa de falhas.
- **Segurança:** Garantir a proteção dos dados dos usuários, com criptografia de informações sensíveis.
- **Escalabilidade:** A plataforma deve ser capaz de crescer e acomodar um número crescente de usuários e livros sem comprometer o desempenho.
- **Acessibilidade:** A plataforma deve ser acessível para pessoas com deficiências, com recursos como leitura de tela e navegação simples.

## 2.3 Atores e Casos de Uso
### Atores
- **Leitores:** Usuários que registram livros para troca, buscam livros e participam de clubes de leitura.
- **Administrador:** Responsável pela moderação de conteúdo, pela manutenção da plataforma e pelo gerenciamento de usuários.
- **Bibliotecas Comunitárias:** Parceiros que contribuem com livros para a plataforma e organizam eventos de leitura.
- **Sistema de Recomendação:** Responsável por sugerir livros com base nos gostos e preferências dos usuários.

### Casos de Uso
- **Cadastrar Livro:** O usuário pode registrar um livro disponível para troca.
- **Buscar Livro:** O usuário pode procurar livros disponíveis, filtrando por gênero, autor ou estado de conservação.
- **Trocar Livro:** O usuário pode entrar em contato com outro usuário para realizar a troca de livros.
- **Participar de Clube de Leitura:** O usuário pode se inscrever em clubes de leitura temáticos para discutir livros com outros participantes.
- **Avaliar Livro:** O usuário pode deixar uma avaliação sobre o estado de conservação de um livro compartilhado.
- **Criar Lista de Desejos:** O usuário pode criar uma lista de livros que gostaria de receber em troca.
- **Gerenciar Conta:** O administrador pode gerenciar as contas dos usuários e moderar as trocas de livros.

## 3. Modelo Conceitual do Projeto

## Introdução
O modelo conceitual do projeto "Plataforma de Troca de Livros Comunitária" representa a estrutura fundamental do sistema, detalhando as principais entidades envolvidas e seus relacionamentos. O objetivo deste modelo é fornecer uma visão clara da organização dos dados e da interação entre os diferentes elementos do sistema.

## Entidades e Relacionamentos
O sistema é composto por várias entidades interconectadas que suportam a troca de livros, a interação entre usuários e a administração da plataforma. As principais entidades são:

### 1. **Usuário**
Representa os participantes da plataforma que cadastram livros, realizam trocas, avaliam obras e participam de clubes de leitura.
- **Atributos:** ID, Nome, Email, Senha, Data de Cadastro.
- **Relacionamentos:**
  - Pode **cadastrar** vários livros.
  - Pode **realizar** trocas com outros usuários.
  - Pode **escrever** avaliações sobre livros.
  - Pode **participar** de clubes de leitura.

### 2. **Livro**
Cada livro disponível na plataforma tem informações detalhadas, como título, autor e estado de conservação.
- **Atributos:** ID, Título, Autor, Gênero, Estado de Conservação, Disponibilidade.
- **Relacionamentos:**
  - Pertence a um **usuário** que o cadastrou.
  - Pode ser **trocado** por outro livro.
  - Pode ser **avaliado** por usuários.

### 3. **Troca**
Define o processo de troca entre dois usuários, garantindo um controle adequado do sistema.
- **Atributos:** ID, ID do Usuário de Origem, ID do Usuário de Destino, ID do Livro de Origem, ID do Livro de Destino, Status, Data da Troca.
- **Relacionamentos:**
  - Relaciona dois **usuários** e dois **livros**.
  - Pode ser **moderada** por um administrador.

### 4. **Avaliação**
Permite que os usuários avaliem os livros com notas e comentários, ajudando na credibilidade das trocas.
- **Atributos:** ID, ID do Usuário, ID do Livro, Nota, Comentário.
- **Relacionamentos:**
  - Cada avaliação pertence a um **usuário**.
  - Cada avaliação está associada a um **livro**.

### 5. **Clube de Leitura**
Funcionalidade da plataforma que permite a criação de grupos temáticos para discussões sobre livros.
- **Atributos:** ID, Nome, Descrição, Data de Criação.
- **Relacionamentos:**
  - Um clube pode ter **múltiplos membros**.
  - É **gerenciado** por um administrador.

### 6. **Participação**
Relação entre usuários e clubes de leitura.
- **Atributos:** ID do Usuário, ID do Clube, Data de Entrada.
- **Relacionamentos:**
  - Cada participação associa um **usuário** a um **clube**.

### 7. **Administrador**
Usuários com permissões especiais para moderação do sistema.
- **Atributos:** ID, Nome, Email.
- **Relacionamentos:**
  - Pode **moderar** trocas.
  - Pode **gerenciar** clubes de leitura.

## Conclusão
O modelo conceitual do projeto fornece uma estrutura clara para a organização dos dados na plataforma. Ele permite compreender a dinâmica do sistema e como os usuários interagem com os livros e entre si, garantindo uma experiência fluida e segura para todos os participantes. Caso sejam necessárias novas funcionalidades, o modelo pode ser expandido para atender às necessidades futuras do projeto.

# 3.1 Diagrama de Atividades - Plataforma de Troca de Livros

Este diagrama representa o fluxo de atividades dentro da plataforma de troca de livros, incluindo interações do usuário, administrador e do próprio sistema.

## Visão Geral

A plataforma permite que usuários cadastrem livros para troca, busquem títulos, participem de clubes de leitura e avaliem trocas realizadas. Administradores gerenciam cadastros e moderações, enquanto o sistema sugere livros e gerencia a segurança dos dados.

## 3.2 Diagrama de Sequência - Plataforma de Troca de Livros

Este diagrama representa a interação sequencial entre os diferentes componentes da plataforma de troca de livros, detalhando as mensagens trocadas entre usuários, administradores e o sistema durante os processos de cadastro, busca, troca e avaliação de livros.

### Visão Geral
O diagrama de sequência ilustra como as ações de um usuário, como cadastrar um livro para troca ou buscar um título, são processadas pela plataforma, com as devidas verificações de segurança e validações realizadas pelo sistema. Ele também mostra a interação entre administradores e a plataforma para gerenciamento de cadastros e moderação de conteúdo, além de como o sistema realiza sugestões personalizadas de livros com base no histórico de trocas e preferências do usuário.


