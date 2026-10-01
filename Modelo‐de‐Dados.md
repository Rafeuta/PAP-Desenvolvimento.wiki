 sistema terá 6 tabelas principais:

utilizadores: Guarda alunos e administradores (portaria/secretaria).
categorias: Tipos de objetos (Eletrónicos, Roupa, Documentos, etc.).
locais: Locais da escola onde os objetos são encontrados/perdidos (Biblioteca, Pavilhão, Refeitório).
objetos: Os itens que foram achados (o catálogo principal).
reclamacoes: Pedidos de posse feitos pelos alunos para os objetos achados.
avisos_perda: Os avisos "Procura-se" criados pelos alunos.
Relacionamentos:

Um utilizador (admin) pode registar vários objetos.
Uma categoria pode ter vários objetos.
Um local pode ter vários objetos.
Um objeto pode ter várias reclamacoes.
Um utilizador (aluno) pode fazer várias reclamacoes e avisos_perda.