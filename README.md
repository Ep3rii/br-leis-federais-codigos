# Leis Federais e Códigos do Brasil

Constituição, códigos e principais leis federais, com texto completo em Markdown e um artigo por linha em JSONL.

## Onde está cada coisa

| Caminho | Conteúdo |
|---|---|
| [llms.txt](llms.txt) | Índice de todas as normas, por tema. Comece por aqui. |
| `textos/markdown/` | Texto completo de cada norma, com metadados no cabeçalho |
| `textos/jsonl/` | Um trecho por linha (artigo, item, súmula ou anexo), para busca semântica e RAG |
| `catalogo/` | Fichas das normas, com o link oficial |
| [organizacao/](organizacao/) | [Qualidade](organizacao/QUALIDADE.md) de cada texto, [pendências](organizacao/PENDENCIAS.md) e [ligações](organizacao/LIGACOES.md) entre as normas |
| [relatorio-coleta.json](relatorio-coleta.json) | Última verificação e falhas |

## Como usar com uma IA

- **Uma norma inteira:** envie o arquivo de `textos/markdown/`.
- **Busca por assunto:** indexe os arquivos de `textos/jsonl/`. Cada linha traz o texto, a hierarquia, a fonte e se o dispositivo está revogado. Veja os [campos](https://github.com/Ep3rii/br-legislacao-nucleo#campos-do-jsonl).
- **Acervo inteiro:** aponte a IA para o `llms.txt`.

Confira o campo `fonte` antes de usar um trecho em documento oficial.

## Atualização

O GitHub Actions verifica as fontes toda semana. Um arquivo só muda quando o texto oficial muda, então o histórico do Git mostra o que foi alterado em cada norma. Falhas ficam em `relatorio-coleta.json`, e o último texto bom é mantido.

## Catálogo

| Arquivo | Normas |
|---|---|
| `catalogo/constitucional.toml` | 5 |
| `catalogo/civil.toml` | 7 |
| `catalogo/penal.toml` | 6 |
| `catalogo/trabalho-previdencia.toml` | 2 |
| `catalogo/tributario-financeiro.toml` | 3 |
| `catalogo/empresarial.toml` | 2 |
| `catalogo/administrativo.toml` | 5 |
| `catalogo/digital.toml` | 2 |
| `catalogo/social-ambiental.toml` | 7 |
| `catalogo/eleitoral.toml` | 1 |

Para incluir uma norma, acrescente uma ficha em `catalogo/` e envie. Os campos estão descritos no [br-legislacao-nucleo](https://github.com/Ep3rii/br-legislacao-nucleo).

## Limites

O acervo cobre as normas mais usadas, não toda a legislação federal. Os textos vêm dos dados abertos do Congresso Nacional, porque o site do Planalto recusa programas automáticos. Medidas provisórias e decretos avulsos não entram; use as fontes oficiais, listadas abaixo.

A conversão é automática e pode conter erros. Estes textos não substituem a publicação oficial.

## Fontes oficiais

- [Portal da Legislação (Planalto)](https://www.planalto.gov.br/ccivil_03/)
- [LexML Brasil](https://www.lexml.gov.br/)
- [Câmara dos Deputados](https://www.camara.leg.br/legislacao)
- [Senado Federal: Normas](https://normas.leg.br/)

## Licença

Código e catálogo sob a licença [MIT](LICENSE). Textos de leis, regulamentos e decisões judiciais não são protegidos por direito autoral (Lei nº 9.610/1998, art. 8º, IV).
