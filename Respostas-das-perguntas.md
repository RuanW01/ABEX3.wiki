1 - Quem são os atores envolvidos no software?
Os atores identificados no projeto são:

Leitor Curioso: Usuário que deseja trocar livros, explorar novos gêneros e autores.
Leitor de Clássicos: Usuário interessado em trocar e encontrar livros clássicos.
Administrador: Responsável pela gestão da plataforma, controle de trocas e moderação de usuários.
Autor Independente: Autores que querem divulgar suas obras para a troca na plataforma.
Doadores: Usuários que querem doar livros para a plataforma sem interesse em trocas.

2 - Quais casos de uso foram identificados?
Os casos de uso identificados no projeto são:

Cadastro de Usuário: O Leitor Curioso se cadastra na plataforma, cria um perfil e insere seus livros.
Busca por Livro: O Leitor de Clássicos pesquisa por livros específicos de sua preferência.
Troca de Livro: O Leitor Curioso negocia a troca de livros com outro usuário, com base na disponibilidade.
Avaliação de Livro: O Leitor Curioso avalia um livro recebido após a troca.
Administração do Sistema: O Administrador monitora o cadastro de livros e usuários, e modera as trocas para garantir qualidade.

3 - Descreva o fluxo principal do caso de uso "Registrar Ligação".

O caso de uso "Registrar Ligação" não foi explicitamente mencionado no texto fornecido, mas com base no contexto, se o "Registrar Ligação" se refere a algum processo de comunicação ou interação entre usuários (como troca de livros ou mensagens), o fluxo principal poderia ser:

O usuário entra em contato com outro usuário para iniciar uma troca ou discussão.
A plataforma registra a comunicação como uma "ligação" ou interação entre usuários.
A troca ou negociação de livros é iniciada com base na disponibilidade.
A comunicação é monitorada até o término da troca ou decisão de não prosseguir.
A interação é registrada na plataforma para referência futura, caso necessário.

4 - Quais são os requisitos funcionais e não-funcionais mais críticos?
Requisitos Funcionais Críticos:

Cadastro de Usuários: Permitir que os usuários criem contas e preencham seus perfis.
Cadastro de Livros: Permitir que os usuários cadastrem os livros que desejam trocar.
Troca de Livros: Implementar um sistema de troca onde os usuários possam negociar livros entre si.
Busca de Livros: Implementar uma funcionalidade de busca para que os usuários encontrem livros desejados.
Requisitos Não-Funcionais Críticos:

Desempenho: A plataforma deve ser capaz de suportar um grande número de usuários simultâneos, com tempo de resposta rápido.
Segurança: Garantir a proteção dos dados pessoais dos usuários, com autenticação robusta e criptografia de dados.
Escalabilidade: A solução deve ser escalável para acomodar o crescimento do número de usuários e livros cadastrados ao longo do tempo.
Usabilidade: A interface deve ser intuitiva e fácil de navegar.

5 - Quais classes (conceitos) foram identificadas no projeto em questão?
As classes ou conceitos identificados no projeto podem incluir:

Usuário: Representa o usuário cadastrado na plataforma.
Livro: Representa os livros cadastrados pelos usuários para troca.
Troca: Representa o processo de negociação e troca de livros entre os usuários.
Perfil: Informações detalhadas de cada usuário, incluindo preferências literárias e histórico de trocas.
Avaliação: Sistema que permite que os usuários avaliem os livros que receberam.
Notificação: Sistema de notificações que informa os usuários sobre atualizações de trocas.

6 - Quais desafios o grupo acredita que surgirão durante o desenvolvimento desse projeto?
Alguns dos desafios esperados no desenvolvimento deste projeto incluem:

Escalabilidade: Garantir que a plataforma seja capaz de lidar com o crescimento do número de usuários e livros sem comprometer o desempenho.
Segurança de Dados: Implementar sistemas robustos para proteger os dados pessoais dos usuários, especialmente considerando a troca de informações pessoais e livros.
Moderação de Conteúdo: Garantir a qualidade das trocas e evitar fraudes ou comportamento indesejado entre os usuários.
Interface de Usuário: Criar uma interface simples e intuitiva, que atenda a diferentes perfis de usuários, incluindo aqueles com menos familiaridade com tecnologia.
Sustentabilidade: Certificar-se de que o modelo de negócios e a gestão da plataforma incentivem a reutilização de livros de maneira sustentável.

7 - Como garantir que o sistema atenda às expectativas dos usuários finais?
Para garantir que o sistema atenda às expectativas dos usuários finais:

Realizar testes de usabilidade com um grupo representativo de usuários para ajustar a interface.
Coletar feedback contínuo durante o desenvolvimento e após o lançamento da plataforma.
Garantir funcionalidades intuitivas e de fácil acesso, como a busca e as trocas de livros.
Oferecer suporte e orientação através de tutoriais ou FAQs para ajudar os usuários a entender como utilizar a plataforma.

8 - Quais tecnologias você sugeriria para o desenvolvimento do sistema?
Para o desenvolvimento da plataforma "Rede de Troca de Livros", as seguintes tecnologias podem ser sugeridas:

Backend: Node.js com Express ou Django (Python) para gerenciamento de usuários, livros e transações.
Frontend: React ou Vue.js para criar uma interface de usuário interativa e responsiva.
Banco de Dados: PostgreSQL ou MongoDB para armazenar dados de usuários, livros, avaliações e trocas.
Autenticação: OAuth 2.0 ou JWT para autenticação e autorização de usuários.
Notificações: Firebase Cloud Messaging para notificar os usuários sobre atualizações.
Hospedagem: AWS ou Google Cloud para garantir escalabilidade e confiabilidade da plataforma.
Essas tecnologias proporcionam uma base sólida para garantir o desenvolvimento de uma plataforma escalável, segura e de fácil manutenção.