email) VALUES ('Teresa ribiro', '2026001', 'terere@email.com');
INSERT INTO alunos (nome, matricula, email) VALUES ('Murilo', '2026002', 'murilo@email.com');
INSERT INTO alunos (nome, matricula, email) VALUES ('Gustavo', '2026003', 'gustavo@email.com');

-- 10 LIVROS
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Dom Casmurro', 'Machado de Assis', 1899);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('O Alquimista', 'Paulo Coelho', 1988);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Grande Sertão: Veredas', 'João Guimarães Rosa', 1956);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Memórias Póstumas de Brás Cubas', 'Machado de Assis', 1881);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Capitães da Areia', 'Jorge Amado', 1937);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Vidas Secas', 'Graciliano Ramos', 1938);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('A Hora da Estrela', 'Clarice Lispector', 1977);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('O Cortiço', 'Aluísio Azevedo', 1890);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('os testamentos', 'maergaret atwood', 1865);
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('o conto da aia', 'margaret atwood', 1928);

-- 15 EMPRÉSTIMOS (Divididos em 3 meses: Agosto, Setembro e Outubro)

-- Mês 1: Agosto / 2026
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (1, 1, '2026-08-01', '2026-08-10');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (2, 2, '2026-08-05', '2026-08-15');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (3, 3, '2026-08-12', '2026-08-20');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (1, 4, '2026-08-18', '2026-08-25');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (2, 5, '2026-08-25', '2026-09-02');

-- Mês 2: Setembro / 2026
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (3, 6, '2026-09-01', '2026-09-10');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (1, 7, '2026-09-07', '2026-09-17');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (2, 8, '2026-09-14', '2026-09-24');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (3, 9, '2026-09-20', '2026-09-30');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (1, 10, '2026-09-28', '2026-10-05');

-- Mês 3: Outubro / 2026
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (2, 1, '2026-10-02', '2026-10-12');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (3, 2, '2026-10-09', '2026-10-19');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (1, 3, '2026-10-15', '2026-10-25');
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (2, 4, '2026-10-22', NULL);
INSERT INTO emprestimos (id_aluno, id_livro, data_emprestimo, data_devolucao) VALUES (3, 5, '2026-10-29', NULL);

-- ========================================================