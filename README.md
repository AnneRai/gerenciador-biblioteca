[README.md](https://github.com/user-attachments/files/36007694/README.md)
# 📚 Gerenciador de Biblioteca em Python

[![Testes](https://github.com/AnneRai/gerenciador-biblioteca/actions/workflows/ci.yml/badge.svg)](https://github.com/AnneRai/gerenciador-biblioteca/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.8%2B-E75480)
![Testes](https://img.shields.io/badge/testes-36%20aprovados-2E7D32)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-F4A6C0)

Sistema de linha de comando para **catalogar livros, cadastrar usuários e controlar empréstimos e devoluções** de uma biblioteca de bairro. Foi desenvolvido como Projeto Integrado do curso de Tecnologia em Ciência de Dados (Anhanguera) e evoluído com um módulo de **análises sobre o histórico de empréstimos**.

O foco do projeto está na **organização do código**: programação orientada a objetos, separação em camadas, exceções próprias, testes automatizados e **nenhuma dependência externa** (só a biblioteca padrão do Python).

## ✨ Funcionalidades

| Área | O que faz |
|---|---|
| Cadastro de livros | Título, autor, ano de publicação e número de cópias, com validação dos dados |
| Cadastro de usuários | Nome, número de identificação (único) e contato |
| Empréstimo | Verifica a disponibilidade, reduz o número de cópias e define o prazo de devolução (7 dias) |
| Devolução | Registra a data de devolução e restaura a cópia disponível |
| Consulta | Por trecho do título, do autor e/ou ano (sem diferenciar maiúsculas de minúsculas) |
| Relatórios | Livros disponíveis, livros emprestados e usuários cadastrados |
| Análises | Livros e autores mais emprestados, usuários mais ativos, taxa de ocupação do acervo, tempo médio de empréstimo e atrasos |
| Persistência | Os dados são salvos e carregados em um arquivo JSON |

## 🖥️ Demonstração

<p align="center">
  <img src="docs/img/execucao-cadastros.png" alt="Menu, cadastros, empréstimo e tratamento de erros" width="640">
</p>

Os erros esperados (livro inexistente, livro indisponível, digitação inválida) mostram uma mensagem clara e o programa volta ao menu, sem encerrar.

<p align="center">
  <img src="docs/img/execucao-consulta.png" alt="Consulta, relatório de emprestados e devolução" width="640">
</p>

### Análises do histórico

O módulo `biblioteca/analises.py` transforma o histórico de empréstimos em indicadores. A imagem abaixo usa **dados fictícios** do script `examples/demo_analises.py`:

<p align="center">
  <img src="docs/img/analises.png" alt="Análises do acervo com dados fictícios" width="640">
</p>

## 🚀 Como executar

Requer Python 3.8 ou superior. Não é preciso instalar nada.

```bash
git clone https://github.com/AnneRai/gerenciador-biblioteca.git
cd gerenciador-biblioteca

python -m biblioteca                 # abre o menu de console
python -m biblioteca --dados meu.json  # usa outro arquivo de dados
python examples/demo_analises.py     # demonstração das análises (dados fictícios)
```

Opcionalmente, `pip install .` cria o comando `biblioteca`.

## 🧪 Testes

```bash
python -m unittest discover -s tests -t . -v
```

São **36 testes** com `unittest`: cadastros válidos e inválidos, empréstimo e devolução (estoque, indisponibilidade, duplicidade, usuário errado), consulta, relatórios, persistência, funções de análise e o menu de console (com a digitação simulada). Os testes rodam automaticamente no GitHub Actions em Python 3.9 a 3.12.

<p align="center">
  <img src="docs/img/testes.png" alt="Resultado dos 36 testes" width="760">
</p>

## 🗂️ Estrutura

```text
gerenciador-biblioteca/
├── biblioteca/
│   ├── modelos.py      # Livro, Usuario e Emprestimo (dataclasses)
│   ├── excecoes.py     # hierarquia de exceções (BibliotecaError)
│   ├── servico.py      # classe Biblioteca: regras de negócio e persistência JSON
│   ├── analises.py     # indicadores sobre o histórico de empréstimos
│   ├── relatorios.py   # formatação das tabelas de texto
│   ├── cli.py          # menu de console
│   └── __main__.py     # python -m biblioteca
├── tests/              # testes automatizados (unittest)
├── examples/           # demonstração das análises
├── docs/img/           # imagens do README
└── .github/workflows/  # integração contínua
```

```mermaid
classDiagram
    class Biblioteca {
        +cadastrar_livro()
        +cadastrar_usuario()
        +emprestar_livro()
        +devolver_livro()
        +consultar_livros()
        +salvar() / carregar()
    }
    class Livro
    class Usuario
    class Emprestimo
    Biblioteca "1" o-- "*" Livro
    Biblioteca "1" o-- "*" Usuario
    Biblioteca "1" o-- "*" Emprestimo
    Emprestimo --> Livro
    Emprestimo --> Usuario
```

## 🧠 Decisões de projeto

- **Camadas separadas:** a interface (`cli.py`) não tem regras de negócio, e as regras (`servico.py`) não fazem entrada nem saída de dados. Dá para trocar o menu por uma API web sem mexer nas regras.
- **Exceções específicas:** `LivroIndisponivelError`, `LivroNaoEncontradoError` e outras herdam de `BibliotecaError`, então quem usa a biblioteca captura só o que precisa.
- **Código testável:** os métodos de empréstimo e devolução aceitam a data (`hoje=`), o que permite testar prazos e atrasos sem depender do relógio.
- **Sem dependências:** facilita rodar, avaliar e fazer o código crescer.

## 🔭 Próximos passos

- Trocar o JSON por **SQLite/PostgreSQL**.
- Multa por atraso e limite de empréstimos por usuário.
- Painel de análises com **pandas** e **Streamlit**.
- API REST (FastAPI) ou interface web.

## 👩‍💻 Autora

**Raianne de Barros Montenegro** — estudante de Tecnologia em Ciência de Dados, Rio de Janeiro. [GitHub](https://github.com/AnneRai)

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
