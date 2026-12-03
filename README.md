# sistemadenotasescolares
# Sistema de Notas Escolares

- **Aluno(a):** Dandara Alicia Germano de Medeiros
- **Matrícula:** 20260010928
- **Disciplina:** Algoritmos e Programação
- **Projeto sorteado:** Sistema de Notas Escolares

## Descrição

Programa em Python, executado no terminal, que cadastra alunos e disciplinas, lança notas em uma matriz aluno × disciplina, calcula médias, mostra boletim individual, tabela geral e estatísticas da turma.

## Como executar

Requisito: Python 3.8 ou superior (não usa bibliotecas externas).

```bash
python main.py
```

Use o menu numérico para navegar. Ordem sugerida: cadastrar alunos (1) → cadastrar disciplinas (2) → lançar notas (3) → consultar (4, 5, 6).

## Estrutura do código

Todo o programa está em um único arquivo, `main.py`, dividido em:

| Parte | Conteúdo |
|---|---|
| Estruturas | `alunos` (lista), `disciplinas` (lista), `notas` (matriz; `-1` = sem nota) |
| Funções com retorno | `ler_nome`, `ler_inteiro`, `ler_nota`, `escolher`, `formatar`, `media_aluno`, `media_disciplina`, `situacao` |
| Procedimentos | `exibir_menu`, `cadastrar_aluno`, `cadastrar_disciplina`, `lancar_nota`, `boletim`, `tabela_geral`, `estatisticas`, `buscar_aluno`, `ordenar_alunos`, `remover_aluno`, `remover_disciplina` |
| Programa principal | Laço do menu interativo no final do arquivo |

## Requisitos atendidos

- Listas: inserir, remover, buscar e ordenar (`alunos`, `disciplinas`)
- Matriz: criação, percurso com laço duplo (`tabela_geral`) e operações (médias)
- Strings: `strip`, `upper`, `lower`, `split`, `join`, fatiamento, `in`, f-strings formatadas
- 8 funções com retorno e 11 procedimentos
- Menu interativo e validação de todas as entradas (nome não vazio, opção, nota de 0 a 10)

## Relatório

Relatório técnico em LaTeX na pasta `relatorio/` (`relatorio.tex` e `relatorio.pdf`).
