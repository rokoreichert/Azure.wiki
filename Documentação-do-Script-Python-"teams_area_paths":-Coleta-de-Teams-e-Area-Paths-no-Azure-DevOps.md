# Documentação do Script Python: Coleta de Teams e Area Paths no Azure DevOps

## Objetivo

Este script tem como objetivo extrair informações dos times (Teams) e suas respectivas áreas (Area Paths) de um ou mais projetos no Azure DevOps. O resultado é salvo em dois arquivos de saída: um em formato CSV e outro em Excel (XLSX).

---

## Requisitos

- Python 3.x
- Variáveis de ambiente definidas:
  - `AZURE_PAT`: Personal Access Token com permissões para ler times e áreas dos projetos.
  - `ORG` (opcional): Nome da organização no Azure DevOps. Padrão: `arezzosa`
  - `PROJECT` (opcional): Lista de projetos separados por vírgula. Padrão: `FUTURO_E-COMMERCE,ZZAPPS,ARZZ`
  - `AZURE_SQUADS` (opcional): Lista de nomes de times a serem filtrados (opcional)

---

## Funcionamento

### 1. Autenticação

Utiliza o `AZURE_PAT` para autenticar via cabeçalho HTTP com `Basic Auth`, codificando o token em base64.

### 2. Funções

#### list\_teams(org, project)

Consulta todos os times de um projeto especificado via chamada à API:

```
GET https://dev.azure.com/{org}/_apis/projects/{project}/teams?api-version=7.1-preview.3
```

#### get\_team\_areas(org, project, team\_name)

Consulta as áreas (Area Paths) atribuídas a um determinado time:

```
GET https://dev.azure.com/{org}/{project}/{team_name}/_apis/work/teamsettings/teamfieldvalues?api-version=7.1-preview.1
```

### 3. Execução principal (main)

- Itera sobre todos os projetos definidos na variável `PROJECT`
- Para cada projeto, busca seus times
- Se `AZURE_SQUADS` estiver definida, filtra apenas os times indicados
- Para cada time, busca as áreas atribuídas
- Monta uma tabela com colunas: `Project`, `TeamName`, `AreaPath`
- Salva os dados em:
  - `teams_area_paths.csv`
  - `teams_area_paths.xlsx`

---

## Saídas Geradas

### Arquivo CSV: `teams_area_paths.csv`

### Arquivo Excel: `teams_area_paths.xlsx`

| Project            | TeamName   | AreaPath                |
| ------------------ | ---------- | ----------------------- |
| FUTURO\_E-COMMERCE | Squad XPTO | FUTURO\_E-COMMERCE\XPTO |
| ZZZAPPS            | FrontTeam  | ZZZAPPS\Front           |

---

## Uso

### Executando o script:

```bash
export AZURE_PAT='seu_token'
export PROJECT='Projeto1,Projeto2'
export AZURE_SQUADS='TimeA,TimeB'
python3 script.py


