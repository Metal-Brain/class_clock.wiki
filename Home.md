## Padrões (Convenções)
### 1. Nomenclatura
#### 1.1. Controllers e Rotas
Por conta da utilização do nome do controller na criação das rotas mágicas do CodeIgniter
os nomes dos controllers recebem os nomes dos objetos a serem utilizados.

Por convenção, todos os nomes de controllers devem estar no **SINGULAR**
````php
<?php
// Curso terá controle sobre as rotas em http://localhost/curso
class Curso extends CI_Controller {
    // Rota: http://localhost/curso/index
    //       http://localhost/curso
    public function index() { echo 'página inicial'; }

    // Rota: http://localhost/curso/cadastrar
    public function cadastrar() { echo 'cadastro de curso'; }
}
````

#### 1.2 Nomes das funções no controller
- **index**: Lista de resultados, página inicial;
- **cadastrar**: Formulário de cadastro;
- **salvar**: Método que gera o modelo com base no formuário e salva no banco;
- **editar**: Formulário de edição;
- **atualizar**: Atualiza os dados no banco;
- **deletar**: Remove do banco;  

**Obs:** As demais funções necessárias devem seguir este padrão, sendo sempre verbos;  
**Obs²:** Para manter a utilização correta e fácil busca, qualquer função de ação
que não seja lista ou página inicial utilizada no *index* não deve ser implementada
em *index*, masem uma função específica que será chamada.

**Exemplo**: O FPA não tem página inicial, ele vai direto para o cadastro:
````php
<?php
class FPA extends CI_Controller {
    public function index() {
        $this->cadastrar();
    }

    public function cadastrar() {
        // Lógica para o cadastro de FPA
    }
}
````

****

### 2. Modelos e Banco de Dados
#### 2.1 Tabelas e nome de modelos
O nome dos modelos devem seguir o padrão **Tabela_Model**, isso garante que alguma
outra classe sobrescreva ou seja sobrescrita pelo modelo.
E para que o Eloquent (ORM) não gere o nome da tabela para busca, o padrão dele
deve ser sobrescrito.
````php
<?php
class Usuario_Model extends Model {
    // É necessário alterar o valor de $table para que o nome "Usuario_Models"
    // não seja utilizado
    protected $table = 'usuario';
}
````
Algumas regras utilizadas:
 - Nomes de tabelas sempre no **SINGULAR**;
 - Atributos chaves primárias devem se apenas 'id';
 - Id's de chaves estrangeiras sempre no **SINGULAR**;
 - Nome de campos e tabelas em **MINÚSCULO** e utilizando **snake_case**:  
 **Ex:** `cursos_semestres` e `curso_id`;

## 2.2 Chaves primárias
O Eloquent se utiliza das chaves primárias sendo apenas `id`, podem ser
alterados como o nome da tabela, porém recomenda-se manter apenas `id` no banco
para evitar erros de digitação.  
**Obs:** O Eloquent NÃO aceita chave primária composta;

#### 2.3 Chaves estrangeiras
Mais um caso onde entra a diminuição de erros de digitação e diminuição de escrita
de código por convenção.  
O Eloquent utiliza chaves estrangeiras definidas como 'tabela_id', não sendo necessário
informá-las ao criar uma relação no modelo.  
**Ex:** Um horário pertence a um turno, logo a tabela `horario` tem como chave estrangeira
`turno_id`, esta chave sendo no **SINGULAR**;

#### 2.4 Data de criação/atualização
Um modelo Eloquent já busca por padrão 2 campos na tabela, sendo eles o `created_at`
e o `updates_at`, caso não os utilize no banco eles devem ser removidos dizendo que
não os quer utilizar pelo atributo **'timestamps'**:
````php
<?php
class Curso_Model extends Model {
    public $timestamps = false;
}
````
