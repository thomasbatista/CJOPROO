# CJOPROO

Repositório dos trabalhos finais da disciplina de Programação Orientada a Objetos (PROO), do curso superior de Tecnologia em Análise e Desenvolvimento de Sistemas do Instituto Federal de Educação, Ciência e Tecnologia de São Paulo, Campus Campos do Jordão.

**Autor:** Thomas Batista Pinto
**Professor:** Paulo Giovani de Faria Zeferino

## Projetos

| Projeto | Descrição | Pasta | Relatório |
|---|---|---|---|
| FinanQt | Sistema de gestão de despesas pessoais orientado a objetos, com interface gráfica, em C++ e Qt | [finanqt](finanqt/) | [Projeto Final - Qt Creator.pdf](Projeto%20Final%20-%20Qt%20Creator.pdf) |
| Last Wick | Jogo 2D de sobrevivência em visão superior, em C++ com a biblioteca raylib | [lastwick](lastwick/) | [Projeto Final - Jogo C++.pdf](Projeto%20Final%20-%20Jogo%20C%2B%2B.pdf) |

## Estrutura do repositório

```text
CJOPROO/
├── README.md
├── .gitignore
├── Projeto Final - Qt Creator.pdf
├── Projeto Final - Jogo C++.pdf
├── finanqt/
│   ├── CMakeLists.txt
│   ├── README.md
│   ├── src/
│   └── tests/
└── lastwick/
    ├── CMakeLists.txt
    ├── README.md
    ├── src/
    └── tests/
```

## Como compilar

Os dois projetos usam CMake e podem ser abertos diretamente no Qt Creator pelo arquivo `CMakeLists.txt` da respectiva pasta.

- **FinanQt:** requer Qt 6. Instruções completas em [finanqt/README.md](finanqt/README.md).
- **Last Wick:** requer um compilador C++17, CMake e Ninja, e acesso à internet na primeira configuração, quando a raylib é baixada automaticamente. Instruções completas em [lastwick/README.md](lastwick/README.md). Para o modo de demonstração, execute o jogo com o argumento `--demo`.