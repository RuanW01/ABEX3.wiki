CREATE TABLE ADMINISTRADOR (
    id_adm INT PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(100)
);

CREATE TABLE USUARIO (
    id_usuario INT PRIMARY KEY,
    nome VARCHAR(100),
    email VARCHAR(100),
    senha VARCHAR(8),
    data_cadastro TIMESTAMP
);

CREATE TABLE LIVRO (
    id_livro INT PRIMARY KEY,
    titulo VARCHAR(100),
    autor VARCHAR(100),
    genero VARCHAR(45),
    estado_conservacao VARCHAR(45),
    disponibilidade BOOLEAN,
    id_usuario INT,
    FOREIGN KEY (id_usuario) REFERENCES USUARIO(id_usuario)
);

CREATE TABLE TROCA (
    id_troca INT PRIMARY KEY,
    status VARCHAR(45),
    data_troca TIMESTAMP,
    id_adm INT,
    id_livro INT,
    id_usuario_doador INT,
    id_usuario_receptor INT,
    FOREIGN KEY (id_adm) REFERENCES ADMINISTRADOR(id_adm),
    FOREIGN KEY (id_livro) REFERENCES LIVRO(id_livro),
    FOREIGN KEY (id_usuario_doador) REFERENCES USUARIO(id_usuario),
    FOREIGN KEY (id_usuario_receptor) REFERENCES USUARIO(id_usuario)
);

CREATE TABLE AVALIACAO (
    id_avaliacao INT PRIMARY KEY,
    nota FLOAT,
    comentario TEXT,
    id_usuario INT,
    id_livro INT,
    FOREIGN KEY (id_usuario) REFERENCES USUARIO(id_usuario),
    FOREIGN KEY (id_livro) REFERENCES LIVRO(id_livro)
);

CREATE TABLE CLUBE_DE_LEITURA (
    id_clube INT PRIMARY KEY,
    nome VARCHAR(100),
    descricao VARCHAR(255),
    data_criacao TIMESTAMP,
    id_adm INT,
    FOREIGN KEY (id_adm) REFERENCES ADMINISTRADOR(id_adm)
);

CREATE TABLE PARTICIPACAO (
    id_participacao INT PRIMARY KEY,
    data_entrada TIMESTAMP,
    id_clube INT,
    id_usuario INT,
    FOREIGN KEY (id_clube) REFERENCES CLUBE_DE_LEITURA(id_clube),
    FOREIGN KEY (id_usuario) REFERENCES USUARIO(id_usuario)
);
