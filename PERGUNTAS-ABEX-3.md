# Rede de Troca de Livros

## 1. Introdução

### 1.1 Título do Projeto
**Rede de Troca de Livros**

### 1.2 Integrantes da Equipe
- João Decarli
- Rafael
- Ruan
- Guilherme Thomas
- Bernardo Dal Piva

### 1.3 Demandante
**Equipe de Desenvolvimento e Gestão da Plataforma**

### 1.4 Descrição do Projeto
O projeto **Rede de Troca de Livros** visa criar uma plataforma digital para facilitar a troca de livros entre usuários de diferentes perfis literários. A proposta é democratizar o acesso à leitura, incentivar a reutilização de livros e promover a construção de uma comunidade de leitores. A plataforma permitirá aos usuários cadastrar livros que desejam trocar e procurar por livros desejados, funcionando como um sistema de trocas direto entre os participantes.

### 1.5 Motivação para realização do Projeto
A motivação para o projeto vem da necessidade de tornar a leitura mais acessível, especialmente considerando a alta de preços de livros novos e a grande quantidade de obras literárias que ficam acumuladas nas prateleiras após serem lidas. A digitalização desse processo de troca permitirá maior eficiência, maior alcance e fortalecerá a comunidade de leitores, além de promover a sustentabilidade ao incentivar a reutilização de livros.

### 1.6 Objetivo do Projeto
O principal objetivo do projeto é desenvolver uma plataforma digital que permita a troca de livros entre usuários, facilitando a descoberta de novos títulos e autores, promovendo o acesso à leitura, a circulação de livros usados e a criação de uma comunidade engajada de leitores. Além disso, a plataforma buscará apoiar a sustentabilidade ao reduzir o desperdício de livros.

---

## 2. Engenharia de Requisitos

### 2.1 Requisitos funcionais
Os requisitos funcionais descrevem as funcionalidades que a plataforma deve oferecer:
- **Cadastro de Usuários:** Permitir que os usuários criem contas e preencham seus perfis.
- **Cadastro de Livros:** Permitir que os usuários cadastrem os livros que desejam trocar.
- **Busca de Livros:** Implementar uma funcionalidade de busca para que os usuários encontrem livros desejados.
- **Troca de Livros:** Implementar um sistema de troca onde os usuários possam negociar livros entre si.
- **Recomendações Personalizadas:** O sistema pode sugerir livros com base no histórico e preferências dos usuários.
- **Avaliação de Livros:** Os usuários poderão avaliar os livros que receberam, garantindo a qualidade das trocas.
- **Filtros de Busca:** Permitirá a pesquisa de livros por gênero, autor e estado de conservação.
- **Notificações:** Os usuários serão notificados sobre novas trocas ou livros disponíveis conforme os interesses cadastrados.
- **Comunicação entre Usuários:** Criar um sistema de mensagens ou chat para facilitar a comunicação durante o processo de troca.

### 2.2 Requisitos não-funcionais e requisitos de qualidade
Os requisitos não-funcionais são relacionados à forma como o sistema deve operar:
- **Desempenho:** A plataforma deve ser capaz de suportar um grande número de usuários simultâneos, com tempo de resposta rápido.
- **Usabilidade:** A interface da plataforma deve ser intuitiva e fácil de navegar, com foco na experiência do usuário.
- **Segurança:** A plataforma deve garantir a proteção dos dados pessoais dos usuários, com autenticação robusta e criptografia de dados.
- **Escalabilidade:** A solução deve ser escalável para acomodar o crescimento do número de usuários e livros cadastrados ao longo do tempo.
- **Acessibilidade:** A plataforma deve ser acessível, com versões compatíveis com dispositivos móveis e diferentes navegadores.
- **Manutenibilidade:** A arquitetura do sistema deve ser modular para facilitar atualizações e manutenção contínua.
- **Confiabilidade:** A plataforma deve ser confiável, minimizando o risco de falhas e perdas de dados.
- **Compatibilidade:** A plataforma deve ser compatível com diferentes sistemas operacionais e dispositivos móveis.

### 2.3 Atores e casos de uso
Os **atores** são as entidades que interagem com o sistema, e os **casos de uso** são as funcionalidades que o sistema oferece para atender às necessidades desses atores. Alguns exemplos incluem:

#### Atores:
- **Leitor Curioso:** Usuário que deseja trocar livros, explorar novos gêneros e autores.
- **Leitor de Clássicos:** Usuário interessado em trocar e encontrar livros clássicos.
- **Administrador:** Responsável pela gestão da plataforma, controle de trocas e moderação de usuários.
- **Autor Independente:** Autores que querem divulgar suas obras para a troca na plataforma.
- **Doadores:** Usuários que querem doar livros para a plataforma sem interesse em trocas.

#### Casos de uso:
- **Cadastro de Usuário:** O Leitor Curioso se cadastra na plataforma, cria um perfil e insere seus livros.
- **Busca por Livro:** O Leitor de Clássicos pesquisa por livros específicos de sua preferência.
- **Troca de Livro:** O Leitor Curioso negocia a troca de livros com outro usuário, com base na disponibilidade.
- **Avaliação de Livro:** O Leitor Curioso avalia um livro recebido após a troca.
- **Administração do Sistema:** O Administrador monitora o cadastro de livros e usuários, e modera as trocas para garantir qualidade.

