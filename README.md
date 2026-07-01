# Sistema Escolar Java - Avaliação

Projeto Java + Spring Boot de um sistema escolar de cadastro.

A atividade era encontrar e corrigir 8 erros no projeto. Os erros estavam espalhados no `pom.xml`, controllers, entidades, DTOs e repository.

Também aproveitei para fazer algumas correções simples no README original, como ajustes de português e correção de nomes de anotações.

## Como executar

Na pasta do projeto, rode:

```bash
mvn clean install
```

Depois:

```bash
mvn spring-boot:run
```

A aplicação roda em:

```text
http://localhost:8080
```

## Erros encontrados

| Nº  | Arquivo                    | O que estava errado                                                            | Correção feita                                                           |
| --- | -------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| 1   | `pom.xml`                  | A dependência web estava como `spring-boot-starter-webmvc`.                    | Troquei para `spring-boot-starter-web`.                                  |
| 2   | `ProfessorController.java` | O método de cadastrar professor estava sem `@Transactional`.                   | Adicionei `@Transactional` no método `cadastrar`.                        |
| 3   | `Aluno.java`               | A entidade `Aluno` estava apontando para a tabela `professores`.               | Corrigi para `@Table(name = "alunos")`.                                  |
| 4   | `DadosListagemAluno.java`  | Na listagem de aluno, `nome` e `email` estavam invertidos.                     | Corrigi a ordem para aparecer nome no campo nome e email no campo email. |
| 5   | `AlunoController.java`     | O método de atualizar aluno estava com `@PostMapping`, igual ao cadastro.      | Troquei para `@PutMapping`.                                              |
| 6   | `Professor.java`           | Ao atualizar o email do professor, o código colocava o email no campo `nome`.  | Troquei `this.nome = dados.email()` por `this.email = dados.email()`.    |
| 7   | `MatriculaController.java` | No delete de matrícula, a URL usava `{id}`, mas o parâmetro estava como `ids`. | Corrigi para `@PathVariable("id") Integer id`.                           |
| 8   | `AlunoRepository.java`     | O repository de aluno usava `String` como tipo do ID.                          | Corrigi para `Integer`, pois o ID de `Aluno` é `Integer`.                |

## Outras correções necessárias

Depois de corrigir o `AlunoRepository`, precisei ajustar alguns pontos que ainda tratavam o ID do aluno como `String`.

No `AlunoController.java`, o delete ficou assim:

```java
@DeleteMapping("/{id}")
@Transactional
public void excluir(@PathVariable Integer id) {
    repository.deleteById(id);
}
```

No `MatriculaController.java`, removi o `.toString()` na busca do aluno:

```java
Aluno aluno = alunoRepository.getReferenceById(dados.alunoId());
```

## Correções no README original

Também corrigi alguns detalhes de escrita no README original, como:

- `ANOTATIONS` para `ANNOTATIONS`;
- `@ResquestBody` para `@RequestBody`;
- pequenos erros de português, como acentuação e explicações mais claras.

## Endpoints testados

Testei os endpoints principais pelo CMD usando `curl`.

### Professores

```http
POST /professores
GET /professores
GET /professores/todos
GET /professores/listar
PUT /professores
DELETE /professores/{id}
```

### Alunos

```http
POST /alunos
GET /alunos
GET /alunos/todos
GET /alunos/listar
PUT /alunos
DELETE /alunos/{id}
```

### Matrículas

```http
POST /matriculas
GET /matriculas
DELETE /matriculas/{id}
```

## Testes realizados

Compilei o projeto com:

```bash
mvn clean install
```

Depois rodei com:

```bash
mvn spring-boot:run
```

Com o servidor ligado, usei comandos `curl` no CMD para testar cadastro, listagem, atualização e exclusão de alunos, professores e matrículas.

Depois das correções, o projeto compilou com `BUILD SUCCESS` e os endpoints responderam corretamente.

## ANNOTATIONS - ANOTAÇÕES

1. Anotações do Spring Web
   `@RequestMapping("/medicos")`
   => Define que a classe está mapeada para a url[endpoint] /medicos.

`@RestController`
=> Define que a classe é uma classe controladora no Spring.

`@GetMapping`
=> Mapeia requisições HTTP GET, geralmente usadas pra consulta ou listagem.

`@PostMapping`
=> Mapeia requisições HTTP POST, geralmente usadas pra cadastro ou envio de dados.

`@PutMapping`
=> Atualiza alguma informação.

`@DeleteMapping`
=> Deleta dados.

`@RequestBody`
=> é utilizada quando você irá receber dados pelo simulador de requisição [insomnia], e informa que os dados serão enviados no corpo da requisição.

`@Autowired`
=> é utilizado quando você está aplicando a injeção de dependência. Ou seja, o Springboot sabe o que a classe(interface) possui de métodos e atributos.

`@Transactional`
=> é utilizado para que o método consiga realizar algum tipo de modelagem(alteração) no BD.

## RELACIONAMENTO ENTRE TABELAS NO SPRINGBOOT

`@OneToOne` -> Um para um. (Uma consulta está ligada a um único médico).
`@OneToMany` -> Um para muitos. (Um médico tem várias consultas).
`@ManyToOne` -> Muitos para um. (Muitas consultas para um paciente).
`@ManyToMany` -> Muitos para Muitos. (Muitos pacientes para muitos médicos).

`Chave Primária (PK)` -> é o atributo(campo) que identifica a tabela(objeto) no BD.
`Chave Estrangeira (FK)` -> é o atributo PK que está mencionado em uma outra tabela, que por sua vez será uma chave estrangeira no BD.

OBS:

1. Sempre defina o lado "dono" da `relação(@JoinColumn)` o lado que tem a `FK(chave estrangeira).`

```

```
