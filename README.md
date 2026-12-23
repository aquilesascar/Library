# Library: Sistema de Biblioteca em Java

Sistema de gerenciamento de biblioteca em modo console, desenvolvido em Java para praticar Programação Orientada a Objetos. Simula a "Biblioteca Municipal de Ouro Branco", com login por perfil, empréstimos, devoluções, relatórios e persistência dos dados em arquivos de texto.

## Funcionalidades

- **Login** por e-mail e senha, com menus diferentes para cada tipo de usuário.
- **Aluno e Professor** (membros da biblioteca):
  - Consultar obras do acervo por ID ou por título.
  - Realizar empréstimo de uma obra pelo título.
  - Limite de empréstimos simultâneos: 2 para alunos e 10 para professores.
  - Empréstimo bloqueado quando a obra não tem exemplares disponíveis.
- **Bibliotecário**:
  - Cadastrar novos usuários (aluno ou professor), sem permitir e-mail duplicado.
  - Registrar devoluções.
  - Gerar relatório de livros atrasados (prazo de 7 dias) e relatório de livros emprestados, salvos em arquivo com a data no nome.
- **Persistência em arquivos**: acervo, alunos, professores e empréstimos são carregados ao iniciar e salvos ao sair pelo menu.

## Conceitos de POO aplicados

- Classe abstrata `Usuario` com o método abstrato `menu`.
- Herança: `Bibliotecario` estende `Usuario`; `MembroBiblioteca` (abstrata) estende `Usuario`; `Aluno` e `Professor` estendem `MembroBiblioteca`.
- Polimorfismo: cada tipo de usuário exibe seu próprio menu após o login.
- Encapsulamento das regras de empréstimo em `Biblioteca` e `MembroBiblioteca`.

## Tecnologias

- Java (usa `java.time.LocalDate`, portanto Java 8 ou superior)
- Leitura e escrita de arquivos com `BufferedReader` e `BufferedWriter`
- Projeto criado no IntelliJ IDEA (`Library.iml`)

## Estrutura

```
src/
├── Main.java                # ponto de entrada
├── SistemaBiblioteca.java   # menu inicial e login
├── Biblioteca.java          # acervo, usuários, empréstimos, arquivos e relatórios
├── Usuario.java             # classe abstrata
├── Bibliotecario.java
├── MembroBiblioteca.java    # classe abstrata para Aluno e Professor
├── Aluno.java
├── Professor.java
├── Obra.java
└── Emprestimo.java
acervo.csv                   # acervo inicial (ID, Título, Quantidade)
acervoAtualizado.txt         # acervo salvo pelo programa (usado se existir)
usuariosAluno.txt            # alunos cadastrados
usuariosProfessor.txt        # professores cadastrados
emprestimos.txt              # empréstimos registrados
```

## Como executar

Os arquivos de dados são lidos e gravados com caminhos relativos, então o programa deve ser executado a partir da raiz do repositório:

```bash
git clone https://github.com/aquilesascar/Library.git
cd Library
javac -d out src/*.java
java -cp out Main
```

O usuário bibliotecário padrão é criado no construtor de `Biblioteca.java`. Para que as alterações sejam salvas nos arquivos, encerre o programa pela opção "Sair" do menu inicial.

## Autores

- Aquiles Ascar ([@aquilesascar](https://github.com/aquilesascar))
- Estella Moreira ([@Estella008](https://github.com/Estella008))
