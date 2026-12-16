# Cestas de Natal — prestação de contas

Página pública da arrecadação voluntária para as cestas de Natal dos
trabalhadores terceirizados do IFMG Campus Formiga, publicada no GitHub Pages.

São divulgados apenas totais agregados — nenhum doador é identificado.

## Como atualizar a página pública

Os números da página vêm do arquivo **`dados.json`**. Para atualizar:

1. Abra o `dados.json` aqui no GitHub e clique no lápis (**Edit this file**).
2. Altere os valores (veja os campos abaixo).
3. Clique em **Commit changes**. Em um ou dois minutos a página pública já
   mostra os novos valores.

Se preferir, peça ao Muse para atualizar — ele edita o `dados.json` por você.

### Campos do `dados.json`

| Campo | O que é | Exemplo |
|---|---|---|
| `atualizado_em` | Data e hora da última atualização | `"16/12/2026 13:56"` |
| `status` | Situação da campanha | `"Arrecadação em andamento"` |
| `meta` | Meta da campanha em reais (número); `0` ou ausente esconde o card de meta | `2500` |
| `total_arrecadado` | Total arrecadado em reais (número) | `1234.56` |
| `numero_doadores` | Quantidade de doadores | `25` |
| `cestas_previstas` | Cestas previstas / beneficiários | `21` |
| `cestas_entregues` | Cestas já entregues | `0` |
| `entrega` | Data e hora da entrega | `"21/12/2026 às 16:00"` |
| `inicio_arrecadacao` | Início da campanha | `"16/12/2026"` |
| `encerramento_contribuicoes` | Prazo final para contribuir (vazio = a definir) | `"18/12/2026"` |
| `compra_e_montagem` | Data da compra/montagem (vazio = a definir) | `"19/12/2026"` |
| `itens_da_cesta` | Lista de itens da cesta | `["Panetone", "Arroz 5 kg"]` |
| `despesas` | Lista de despesas | ver abaixo |
| `notas_fiscais` | Lista de notas fiscais | ver abaixo |

Percentual da meta, quanto falta para atingi-la, contribuição média,
total de despesas, saldo e custo médio por cesta são
**calculados automaticamente** pela página — não precisam ser informados.

Valores monetários são números, com ponto para os centavos: `1234.56`
significa R$ 1.234,56. Todas as datas usam o formato brasileiro
**DD/MM/AAAA** (com `HH:MM` quando há hora).

### Despesas

Cada despesa é um item da lista `despesas`:

```json
"despesas": [
  { "data": "19/12/2026", "descricao": "Compra dos itens das cestas", "valor": 987.65 }
]
```

### Notas fiscais

1. Suba o arquivo da nota (imagem JPG/PNG ou PDF) na pasta `assets/notas/`
   aqui no GitHub (**Add file → Upload files** dentro da pasta).
2. Referencie o arquivo no `dados.json`:

```json
"notas_fiscais": [
  { "arquivo": "nota-mercado.pdf", "descricao": "Nota fiscal — compra dos itens" }
]
```

A página mostra a prévia da nota e um botão para baixar o arquivo.

## Arquivos

- `index.html` — a página pública (visual e comportamento; não precisa mexer).
- `dados.json` — os números da campanha; é este arquivo que se atualiza.
- `assets/notas/` — arquivos das notas fiscais das compras.
