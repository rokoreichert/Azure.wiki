## Objetivo

Esta documentação tem como objetivo explicar em detalhes técnicos e com linguagem acessível o funcionamento de um script Python que acessa a API do Azure DevOps, coleta os times de projetos e suas respectivas áreas (area paths), e exporta os dados em formato CSV e Excel. Essa abordagem híbrida atende desde usuários iniciantes até desenvolvedores experientes.

---

## Requisitos

Antes de utilizar o script, é necessário:

- Ter o **Python 3** instalado.
- Ter um **Personal Access Token (PAT)** válido do Azure DevOps com permissões de leitura nos projetos e times.
- Ter acesso aos projetos da organização no Azure DevOps.

### Bibliotecas utilizadas:

- `os`: acesso a variáveis de ambiente.
- `base64`: codificação de autenticação.
- `requests`: chamadas HTTP à API do Azure DevOps.
- `pandas`: organização e exportação de dados.
- `time`: cálculo do tempo de execução.

### Variáveis de ambiente esperadas:

| Variável      | Obrigatório | Descrição                                                                 |
| ------------- | ----------- | ------------------------------------------------------------------------- |
| AZURE\_PAT    | Sim         | Token de acesso ao Azure DevOps                                           |
| ORG           | Não         | Nome da organização (padrão: `arezzosa`)                                  |
| PROJECT       | Não         | Lista de projetos separados por vírgula (padrão: `FUTURO_E-COMMERCE,...`) |
| AZURE\_SQUADS | Não         | Lista de nomes de times a filtrar (opcional)                              |

---

## Visão Geral do Funcionamento

1. **Autenticação**: Gera o cabeçalho de autenticação usando o token (PAT).
2. **Iteração sobre Projetos**: Para cada projeto definido, busca todos os times.
3. **Filtro Opcional por Squad**: Permite limitar os times com base na variável `AZURE_SQUADS`.
4. **Coleta de Áreas**: Busca as áreas associadas a cada time.
5. **Exportação**: Gera dois arquivos com os dados (`.csv` e `.xlsx`).

---

## Exemplo de resultado

| Project            | TeamName   | AreaPath                |
| ------------------ | ---------- | ----------------------- |
| FUTURO\_E-COMMERCE | Squad XPTO | FUTURO\_E-COMMERCE\XPTO |
| ZZZAPPS            | FrontTeam  | ZZZAPPS\Front           |

---

## Como executar o script

### 1. Configure as variáveis de ambiente:

```bash
export AZURE_PAT='seu_token_aqui'
export PROJECT='Projeto1,Projeto2'
export AZURE_SQUADS='SquadA,SquadB'  # opcional
```

### 2. Execute o script:

```bash
python3 script.py
```

Os arquivos `teams_area_paths.csv` e `teams_area_paths.xlsx` serão gerados no mesmo diretório do script.

---

## Código Fonte com Comentários

```python
#!/usr/bin/env python3
import os
import base64
import requests
import pandas as pd
import time

# Marca o início da execução para calcular o tempo total
time_start = time.time()

# Define a organização e os projetos a serem processados
ORG = os.getenv("ORG", "arezzosa").strip()
projects_env = os.getenv("PROJECT", "FUTURO_E-COMMERCE,ZZAPPS,ARZZ").strip()
PROJECTS = [p.strip() for p in projects_env.split(",") if p.strip()]

# Recupera o token de autenticação (PAT)
PAT = os.getenv("AZURE_PAT", "").strip()
if not PAT:
    raise EnvironmentError("Defina a variável de ambiente AZURE_PAT")

# Gera o cabeçalho de autenticação em Base64
encoded_token = base64.b64encode(f":{PAT}".encode("utf-8")).decode("utf-8")
HEADERS = {
    "Authorization": f"Basic {encoded_token}",
    "Content-Type":  "application/json"
}

# Define as versões da API utilizadas
API_VERSION_TEAMS = "7.1-preview.3"
API_VERSION_AREAS = "7.1-preview.1"

# Função que retorna os times de um projeto
def list_teams(org: str, project: str) -> list[dict]:
    url = f"https://dev.azure.com/{org}/_apis/projects/{project}/teams"
    params = {"api-version": API_VERSION_TEAMS}
    resp = requests.get(url, headers=HEADERS, params=params)
    resp.raise_for_status()
    return resp.json().get("value", [])

# Função que retorna as áreas atribuídas a um time específico
def get_team_areas(org: str, project: str, team_name: str) -> list[dict]:
    url = f"https://dev.azure.com/{org}/{project}/{team_name}/_apis/work/teamsettings/teamfieldvalues"
    params = {"api-version": API_VERSION_AREAS}
    resp = requests.get(url, headers=HEADERS, params=params)
    resp.raise_for_status()
    return resp.json().get("values", [])

# Função principal

def main():
    all_rows = []

    for project in PROJECTS:
        print(f"➡️ Processando projeto: {project}")
        teams = list_teams(ORG, project)
        print(f"✔️ Encontrados {len(teams)} times")

        # Se houver filtro de squads, aplica
        squads_env = os.getenv("AZURE_SQUADS", "").strip()
        if squads_env:
            desired = [s.strip() for s in squads_env.split(",") if s.strip()]
            print(f"📌 Filtrando times: {desired}")
            teams = [t for t in teams if t.get("name") in desired]
            missing = set(desired) - {t.get("name") for t in teams}
            if missing:
                print(f"⚠️ Times não encontrados: {missing}")

        for team in teams:
            name = team.get("name")
            areas = get_team_areas(ORG, project, name)
            if not areas:
                all_rows.append({"Project": project, "TeamName": name, "AreaPath": ""})
            else:
                for area in areas:
                    all_rows.append({
                        "Project":  project,
                        "TeamName": name,
                        "AreaPath": area.get("value", "")
                    })

    df = pd.DataFrame(all_rows)
    df.to_csv("teams_area_paths.csv", index=False, encoding="utf-8-sig")
    df.to_excel("teams_area_paths.xlsx", index=False)

    elapsed = int(time.time() - time_start)
    print(f"✅ Exportação concluída em {elapsed}s")

# Execução principal
if __name__ == "__main__":
    main()
```

---

## Melhorias Futuras Sugeridas

- Adição de tratamento de erros personalizado para chamadas de API.
- Suporte a argumentos via linha de comando (`argparse`).
- Exportação adicional em formato JSON ou banco de dados.
- Implementação de logs com `logging`.
- Testes unitários para funções individuais.

---

## Conclusão

Este script é útil para equipes que precisam documentar, auditar ou analisar a estrutura de times e áreas configuradas nos projetos do Azure DevOps. A documentação foi construída para ser acessível a quem tem pouca familiaridade com programação, mas completa o suficiente para devs avançados personalizarem e evoluírem a ferramenta conforme necessário.

Em caso de dúvidas ou melhorias, colabore ou entre em contato com os responsáveis pela automação.

