# Azure DevOps Work Items Board Time Tracker

## 🔍 Objetivo

Este script coleta e analisa o tempo que cada **Work Item** fechou em determinado intervalo de dias permaneceu em cada **coluna do board Kanban**, por **projeto e time**, dentro de uma organização do Azure DevOps.

Ideal para gerar **indicadores de fluxo**, como tempo de permanência em cada estágio do trabalho, distribuído por time e tipo de item.

---

## ⚖️ Tecnologias Utilizadas

- Python 3.9+
- [Azure DevOps REST API](https://learn.microsoft.com/en-us/rest/api/azure/devops/?view=azure-devops-rest-7.1)
- `pandas` para manipulação e exportação de dados
- `requests` para chamadas HTTP
- `base64`, `datetime`, `os`, `time` para lógica geral

---

## ⚙️ Variáveis de Ambiente Necessárias

| Variável            | Tipo    | Obrigatório | Exemplo             | Descrição                                                            |
| ------------------- | ------- | ----------- | ------------------- | -------------------------------------------------------------------- |
| `AZURE_PAT`         | string  | Sim         | `xyz123...`         | Token de acesso pessoal gerado no Azure DevOps (escopo: Work Items). |
| `ORG`               | string  | Sim         | `minha-org`         | Nome da organização no Azure DevOps.                                 |
| `PROJECT`           | string  | Sim         | `ProjetoA,ProjetoB` | Lista separada por vírgulas de projetos a serem analisados.          |
| `AZURE_DAYS_WINDOW` | inteiro | Não         | `30`                | Quantidade de dias retroativos. Default: `30`.                       |
| `AZURE_SQUADS`      | string  | Não         | `Time1,Time2`       | Lista de squads a filtrar (caso deseje limitar a alguns times).      |

---

## 📊 Saída Gerada

Dois arquivos com os dados coletados:

- `workitems_column_times.csv`
- `workitems_column_times.xlsx`

### Estrutura das colunas

| Coluna         | Descrição                                      |
| -------------- | ---------------------------------------------- |
| `Project`      | Nome do projeto                                |
| `WorkItemID`   | ID do Work Item                                |
| `Team`         | Nome do time associado                         |
| `Title`        | Título do item                                 |
| `WorkItemType` | Tipo (Feature, Bug, User Story, etc)           |
| `Board`        | Nome do board (Epics, Features, Stories)       |
| `AreaPath`     | Caminho de área completo                       |
| `Column`       | Nome da coluna do board onde o item permaneceu |
| `SplitState`   | Estado (Doing/Done) se a coluna for dividida   |
| `Start`        | Data/hora de entrada na coluna                 |
| `End`          | Data/hora de saída da coluna (ou fechamento)   |
| `Days`         | Quantidade de dias (em decimal) na coluna      |
| `ClosedDate`   | Data/hora do fechamento do item                |

---

## 🛠️ Fluxo de Execução

```mermaid
graph TD
    A[Carregar variáveis e autenticação] --> B[Listar projetos e times]
    B --> C[Mapear AreaPaths por time]
    C --> D[Buscar colunas split por board]
    D --> E[Executar WIQL para buscar itens fechados]
    E --> F[Iterar revisões de cada item]
    F --> G[Detectar mudanças de coluna e tempo]
    G --> H[Montar linhas com dados de tempo]
    H --> I[Exportar para CSV/XLSX]
```

---

## 📅 Exemplo de Execução

```bash
export AZURE_PAT="<seu_pat_aqui>"
export ORG="minha-org"
export PROJECT="ProjetoA,ProjetoB"
export AZURE_DAYS_WINDOW=30
python workitems_column_times.py
```

---

## ❌ Possíveis Erros Comuns

- **401 Unauthorized**: token inválido ou expirado
- **403 Forbidden**: PAT sem permissões suficientes
- **404 Not Found**: projeto ou time não encontrado

---

## 🚀 Sugestões de Evolução

- Converter para Azure Function ou Lambda e agendar execuções periódicas
- Salvar os dados em banco relacional
- Criar API de consulta ou dashboard via Streamlit
- Integrar com Power BI com atualização automatizada

---

Para mais detalhes sobre o funcionamento interno, consulte o código-fonte ou fale com o time de BI.

