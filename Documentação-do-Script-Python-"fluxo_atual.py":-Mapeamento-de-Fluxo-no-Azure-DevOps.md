Welcome to the Azure wiki!
# Documentação do Script Python: Mapeamento de Fluxo no Azure DevOps

## 🔖 Objetivo

O objetivo principal deste script é realizar um **mapeamento completo da estrutura de trabalho (Kanban Boards)** dos projetos e squads dentro de uma organização no Azure DevOps. Ele extrai informações sobre:

- Equipes (squads) por projeto
- Area Paths atribuídos a cada equipe
- Colunas dos boards de trabalho: **Epics**, **Features** e **Stories**
- Mapeamentos de estado e divisão das colunas (Doing/Done)

O resultado é exportado em dois arquivos:

- `fluxo_atual.csv`
- `fluxo_atual.xlsx`

Esses arquivos podem ser utilizados para auditorias, padronização de squads ou alimentação de dashboards no Power BI.

---

## 🔧 Como Funciona

O script está dividido em etapas:

### 1. **Configuração Inicial**

- Define organização e projetos a partir de variáveis de ambiente.
- Define o token de acesso (PAT).

```bash
export ORG="nome_da_organizacao"
export PROJECT="Projeto1,Projeto2"
export AZURE_PAT="seu_personal_access_token"
export AZURE_SQUADS="Equipe1,Equipe2"  # opcional
```

### 2. **Autenticação**

- Utiliza o PAT codificado em Base64 para autenticação nas APIs do Azure DevOps.

### 3. **Execução Principal**

- Para cada projeto:
  - Lista equipes (exceto "Architecture").
  - Aplica filtro de squads se definido.
  - Para cada equipe:
    - Busca os Area Paths.
    - Para cada tipo de board (Epics, Features, Stories):
      - Busca colunas, verifica divisão Doing/Done.
      - Extrai mapeamentos de estado e tipos de work item válidos.

### 4. **Exportação Final**

- Concatena todos os dados em um `DataFrame` com `pandas`.
- Exporta para `.csv` e `.xlsx`.

---

## 🔍 Variáveis de Ambiente Necessárias

| Variável       | Obrigatória | Descrição                                    |
| -------------- | ----------- | -------------------------------------------- |
| `ORG`          | Sim         | Nome da organização no Azure DevOps          |
| `PROJECT`      | Sim         | Lista de projetos separados por vírgula      |
| `AZURE_PAT`    | Sim         | Personal Access Token para autenticação      |
| `AZURE_SQUADS` | Não         | Lista de squads a serem filtradas (opcional) |

---

## 🗊 Estrutura do Output

Cada linha dos arquivos gerados representa:

- Projeto
- Equipe
- Area Path da equipe
- Tipo de board (Epics, Features, Stories)
- Nome da coluna
- Se é uma coluna dividida (Doing/Done)
- Estados mapeados na coluna
- Tipos de item de trabalho aceitos

---

## 📚 Exemplo de Uso

1. Defina as variáveis de ambiente no terminal:

```bash
export ORG="arezzosa"
export PROJECT="FUTURO_E-COMMERCE,ZZAPPS"
export AZURE_PAT="<seu-token>"
```

2. Execute o script:

```bash
python3 script_fluxo.py
```

3. Verifique os arquivos `fluxo_atual.csv` e `fluxo_atual.xlsx` na mesma pasta.

---

## ✨ Benefícios

- Automatiza a coleta de estrutura dos boards.
- Facilita auditorias e comparações entre squads.
- Permite integração com Power BI para dashboards gerenciais.

---

Se quiser expandir esse script para capturar métricas de cards (work items), posso te ajudar a evoluí-lo também!

