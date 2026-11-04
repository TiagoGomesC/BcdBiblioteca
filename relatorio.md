```mermaid
erDiagram
alunos ||--o{ emprestimos : realiza
    livros ||--o{ emprestimos : retirado
alunos {
    int id_aluno PK
    string nome
    string matricula UK
    string email
    timestamp data_cad
}

livros {
    int id_livro PK
    string titulo
    string autor
    int ano_publicacao
    timestamp data_cad
}

emprestimos {
    int id_emprestimo PK
    int id_aluno FK
    int id_livro FK
    date data_emprestimo
    date data_devolucao
    timestamp data_cad

}
```