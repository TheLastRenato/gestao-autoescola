# Sistema de gestão para autoescolas

Projeto de desenvolvimento web em PHP e MySQL para organizar cadastros e operações de uma autoescola.

## Funcionalidades

- Login, logout e verificação de sessão.
- Cadastro, consulta, edição e exclusão de alunos, instrutores e veículos.
- Agendamento de aulas e gerenciamento de registros.
- Área de relatórios e navegação lateral.

## Tecnologias

PHP · MySQL · HTML · CSS

## Estrutura

| Arquivo ou módulo | Responsabilidade |
| --- | --- |
| `login.php`, `autenticar.php`, `verificar_login.php` | Autenticação e sessão |
| `cadastro-alunos.php`, `consulta-alunos.php` | Gestão de alunos |
| `cadastro-instrutores.php`, `consulta-instrutores.php` | Gestão de instrutores |
| `cadastro-veiculos.php`, `consulta-veiculos.php` | Gestão de veículos |
| `agendamento.php`, `agendar.php` | Agendamentos |
| `relatorios.php` | Relatórios |
| `conexao.php` | Conexão ao banco |

## Configuração local

Requisitos: PHP com extensão MySQL e servidor MySQL.

```bash
git clone https://github.com/TheLastRenato/gestao-autoescola.git
cd gestao-autoescola
```

Configure a conexão localmente em `conexao.php`, sem publicar credenciais. O esquema SQL não está presente na árvore atual; será necessário recuperá-lo ou recriar as tabelas compatíveis antes de usar o sistema.

```bash
php -S localhost:8000
```

Acesse `http://localhost:8000/login.php` após configurar o banco.

## Estado do projeto

Projeto de estudo. A execução não foi testada nesta revisão documental. Antes de disponibilizar em produção, revise autenticação, autorização, consultas SQL e gerenciamento de segredos.

Documentação complementar: [Visão do projeto](Vis%C3%A3oDoProjeto.md).
