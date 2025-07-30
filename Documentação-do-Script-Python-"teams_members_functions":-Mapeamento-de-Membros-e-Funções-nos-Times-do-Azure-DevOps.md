## Objetivo

Este script coleta dados detalhados sobre os membros de times (squads) de projetos do Azure DevOps, incluindo:

- Nome do time (squad)
- AreaPath associado ao time
- Nome, e-mail e função (ex: Backend, QA, PO, etc.) de cada membro

O resultado é exportado nos arquivos:

- `teams_members_functions.csv`
- `teams_members_functions.xlsx`

---

## Requisitos

- Python 3 instalado
- Token de acesso (PAT) com permissões de leitura em organização e Graph API
- Biblioteca `pandas`, `requests`, `openpyxl`

### Variáveis de ambiente

| Variável      | Obrigatório | Descrição                                                   |
| ------------- | ----------- | ----------------------------------------------------------- |
| AZURE\_PAT    | Sim         | Token de acesso pessoal                                     |
| ORG           | Não         | Nome da organização (padrão: `arezzosa`)                    |
| PROJECT       | Não         | Lista de projetos (padrão: `FUTURO_E-COMMERCE,ZZAPPS,ARZZ`) |
| AZURE\_SQUADS | Não         | Lista de squads a filtrar (opcional)                        |

---

## Requisitos de Estrutura no Azure DevOps

Para que o mapeamento de funções funcione corretamente:

1. **Grupos nomeados conforme funções** (ex: `Backend`, `QA`, `UX`, etc.) **devem existir no projeto**, conforme a variável `FUNCS` no script.
2. **Cada usuário deve estar cadastrado no grupo correspondente à sua função.**
3. Além disso, o **usuário também precisa estar vinculado ao time (squad)** no Azure DevOps para que a associação entre squad e função seja reconhecida.

📸 Exemplo na interface do Azure DevOps (aba *Permissions* do projeto):

- Grupos: `Backend`, `Frontend`, `PO`, `QA`, `UX`, entre outros
- Cada grupo pode ser visualizado e gerenciado em: `Project Settings > Permissions > Groups`

---

## Funcionalidades

1. **Lista squads de projetos**
2. **Recupera AreaPath dos squads**
3. **Obtém o ID do projeto e seu scopeDescriptor**
4. **Lista todos os Graph Groups (grupos de função e squads)**
5. \*\*Mapeia membros das funções definidas em \*\*\`\`
6. **Monta lista completa dos membros dos squads, cruzando com as funções**
7. **Exporta o resultado para CSV e Excel**

---

## Exemplo de Saída

| Project            | Team     | AreaPath        | DisplayName   | MailAddress                              | Função  |
| ------------------ | -------- | --------------- | ------------- | ---------------------------------------- | ------- |
| FUTURO\_E-COMMERCE | Squad XP | FUTURO\Squad XP | João da Silva | [joao@email.com](mailto\:joao@email.com) | Backend |

---

## Como Executar

```bash
export AZURE_PAT='seu_token'
export PROJECT='Projeto1,Projeto2'
export AZURE_SQUADS='Time A,Time B'  # opcional
python3 script.py
```

---

## Explicação do Código com Comentários

```python
#!/usr/bin/env python3
# Importa bibliotecas necessárias
import os, base64, logging, requests, pandas as pd, time

# ─────────────────────────── CONFIGURAÇÕES INICIAIS ───────────────────────────

# Define a organização do Azure DevOps pela variável de ambiente ORG
ORG = os.getenv("ORG", "arezzosa").strip()

# Captura a lista de projetos (separados por vírgula) da variável PROJECT
projects_env = os.getenv("PROJECT", "FUTURO_E-COMMERCE,ZZAPPS,ARZZ").strip()
PROJECTS = [p.strip() for p in projects_env.split(",") if p.strip()]

# Define o PAT via variável de ambiente ou string fixa (não recomendado em produção)
PAT = os.getenv("AZURE_PAT") or "SEU_PERSONAL_ACCESS_TOKEN"

# Define as versões das APIs usadas
CORE_API   = "7.1-preview.3"    # Usada para projetos e squads
TEAMS_API  = "7.1-preview.1"    # Usada para buscar o AreaPath dos times
GRAPH_API  = "6.0-preview.1"    # Usada para usuários e grupos (Graph API)

# Define os nomes de grupos de função que o script tentará mapear
FUNCS = ["Backend", "Frontend", "PO", "QA", "UX"]

# ─────────────────────────── CONFIGURAÇÃO DE LOG ───────────────────────────

# Define o formato dos logs e o nível mínimo como INFO
logging.basicConfig(level=logging.INFO, format="[%(levelname)s] %(message)s")
logger = logging.getLogger()

# ─────────────────── AUTENTICAÇÃO ───────────────────────

# Se PAT não estiver definido, interrompe a execução
if not PAT:
    raise RuntimeError("Defina AZURE_PAT ou insira seu PAT na variável PAT")

# Codifica o PAT em base64 no formato necessário para autenticação Basic
token = base64.b64encode(f":{PAT}".encode()).decode()

# Cabeçalhos que serão usados em todas as chamadas à API
HEADERS = {"Authorization": f"Basic {token}", "Content-Type": "application/json"}

# ─────────────────── FUNÇÃO PRINCIPAL ───────────────────────

def main():
    all_rows = []  # Lista para armazenar os dados finais exportados
    start = time.time()  # Marca o tempo inicial de execução

    for PROJECT in PROJECTS:
        logger.info(f"=== Iniciando export para projeto: {PROJECT} ===")

        # 1) Lista squads (times) do projeto
        url_teams = f"https://dev.azure.com/{ORG}/_apis/projects/{PROJECT}/teams"
        resp = requests.get(url_teams, headers=HEADERS, params={"api-version": CORE_API})
        resp.raise_for_status()
        squad_names = [t["name"] for t in resp.json().get("value", [])]
        logger.info(f"Encontradas {len(squad_names)} squads no projeto {PROJECT}")

        # 1b) Aplica filtro opcional de squads, se variável AZURE_SQUADS estiver definida
        squads_env = os.getenv("AZURE_SQUADS", "").strip()
        if squads_env:
            desired = [s.strip() for s in squads_env.split(",") if s.strip()]
            logger.info(f"📌 Filtrando squads em AZURE_SQUADS: {desired}")
            filtered = [s for s in squad_names if s in desired]
            missing = set(desired) - set(filtered)
            if missing:
                logger.warning(f"⚠️ Squads não encontrados: {missing}")
            squad_names = filtered
        else:
            logger.info("ℹ️ Nenhum filtro AZURE_SQUADS definido; processando todas squads.")

        # 2) Busca o AreaPath de cada squad
        squad_info = {}
        for name in squad_names:
            url_area = f"https://dev.azure.com/{ORG}/{PROJECT}/{name}/_apis/work/teamsettings/teamfieldvalues"
            r = requests.get(url_area, headers=HEADERS, params={"api-version": TEAMS_API})
            if r.status_code != 200:
                logger.warning(f"Falha ao obter AreaPath de {name}: {r.status_code}")
                ap = f"{PROJECT}\{name}"
            else:
                vals = r.json().get("values", [])
                ap = vals[0].get("value") if vals else f"{PROJECT}\{name}"
            squad_info[name] = {"areaPath": ap}
        logger.info("AreaPath de todas as squads carregados")

        # 3) Busca o ID do projeto e o descriptor necessário para uso na Graph API
        proj = requests.get(f"https://dev.azure.com/{ORG}/_apis/projects/{PROJECT}",
                            headers=HEADERS, params={"api-version": CORE_API})
        proj.raise_for_status()
        project_id = proj.json()["id"]
        logger.info(f"Project ID: {project_id}")

        # Busca o scopeDescriptor com base no ID do projeto
        graph_base = f"https://vssps.dev.azure.com/{ORG}"
        desc = requests.get(f"{graph_base}/_apis/graph/descriptors/{project_id}",
                            headers=HEADERS, params={"api-version": GRAPH_API})
        desc.raise_for_status()
        scope_desc = desc.json()["value"]
        logger.info(f"ScopeDescriptor: {scope_desc}")

        # 4) Recupera todos os Graph Groups disponíveis no escopo do projeto
        grps = requests.get(f"{graph_base}/_apis/graph/groups",
                            headers=HEADERS,
                            params={"scopeDescriptor": scope_desc, "api-version": GRAPH_API})
        grps.raise_for_status()
        all_groups = grps.json().get("value", [])
        group_map = {g["displayName"]: g["descriptor"] for g in all_groups}
        logger.info(f"Recuperados {len(group_map)} Graph-groups")

        # 5) Mapeia os usuários que pertencem aos grupos de função
        func_map = {}
        for func in FUNCS:
            desc_f = group_map.get(func)
            if not desc_f:
                logger.warning(f"Grupo função '{func}' não encontrado")
                continue
            mems = requests.get(f"{graph_base}/_apis/graph/memberships/{desc_f}",
                                headers=HEADERS,
                                params={"direction": "down", "api-version": GRAPH_API})
            for m in mems.json().get("value", []):
                md = m.get("memberDescriptor")
                ux = requests.get(f"{graph_base}/_apis/graph/users/{md}",
                                  headers=HEADERS, params={"api-version": GRAPH_API})
                if ux.status_code == 200:
                    uname = ux.json().get("principalName")
                    func_map[uname] = func  # Associa o usuário à função
        logger.info(f"Mapeadas {len(func_map)} usuários→função")

        # 6) Para cada squad, busca seus membros e cruza com o mapa de funções
        for team_name, info in squad_info.items():
            desc_t = group_map.get(team_name)
            if not desc_t:
                logger.warning(f"Squad '{team_name}' não existe em Graph-groups, pulando")
                continue
            ms = requests.get(f"{graph_base}/_apis/graph/memberships/{desc_t}",
                              headers=HEADERS,
                              params={"direction": "down", "api-version": GRAPH_API})
            if ms.status_code != 200:
                logger.warning(f"Falha memberships '{team_name}': {ms.status_code}")
                continue
            members = ms.json().get("value", [])
            logger.info(f"Squad '{team_name}': {len(members)} membros")
            for m in members:
                md = m.get("memberDescriptor")
                ux = requests.get(f"{graph_base}/_apis/graph/users/{md}",
                                  headers=HEADERS, params={"api-version": GRAPH_API})
                if ux.status_code != 200:
                    continue
                u = ux.json()
                uname = u.get("principalName", "")
                all_rows.append({
                    "Project":      PROJECT,
                    "Team":         team_name,
                    "AreaPath":     info.get("areaPath", ""),
                    "DisplayName":  u.get("displayName", ""),
                    "MailAddress":  u.get("mailAddress", ""),
                    "Função":       func_map.get(uname, "")
                })

    # 7) Exporta os resultados para CSV e Excel
    if all_rows:
        df = pd.DataFrame(all_rows)
        df.to_csv("teams_members_functions.csv", index=False, encoding="utf-8-sig")
        df.to_excel("teams_members_functions.xlsx", index=False, engine="openpyxl")
        elapsed = int(time.time() - start)
        logger.info(f"✔ Export concluído: {len(df)} linhas em {elapsed}s")
    else:
        logger.warning("Nenhum registro para exportar.")

# Ponto de entrada do script
if __name__ == "__main__":
    main():
    all_rows = []  # Lista onde os dados coletados serão armazenados
    start = time.time()  # Início da contagem do tempo de execução

    for PROJECT in PROJECTS:
        logger.info(f"=== Iniciando export para projeto: {PROJECT} ===")

        # 1) Lista os squads (times) do projeto
        url_teams = f"https://dev.azure.com/{ORG}/_apis/projects/{PROJECT}/teams"
        resp = requests.get(url_teams, headers=HEADERS, params={"api-version": CORE_API})
        resp.raise_for_status()
        squad_names = [t["name"] for t in resp.json().get("value", [])]

        # 1b) Filtra squads se AZURE_SQUADS estiver definido
        squads_env = os.getenv("AZURE_SQUADS", "").strip()
        if squads_env:
            desired = [s.strip() for s in squads_env.split(",") if s.strip()]
            filtered = [s for s in squad_names if s in desired]
            missing = set(desired) - set(filtered)
            if missing:
                logger.warning(f"⚠️ Squads não encontrados: {missing}")
            squad_names = filtered

        # 2) Recupera o AreaPath de cada squad
        squad_info = {}
        for name in squad_names:
            url_area = f"https://dev.azure.com/{ORG}/{PROJECT}/{name}/_apis/work/teamsettings/teamfieldvalues"
            r = requests.get(url_area, headers=HEADERS, params={"api-version": TEAMS_API})
            if r.status_code != 200:
                logger.warning(f"Falha ao obter AreaPath de {name}")
                ap = f"{PROJECT}\{name}"
            else:
                vals = r.json().get("values", [])
                ap = vals[0].get("value") if vals else f"{PROJECT}\{name}"
            squad_info[name] = {"areaPath": ap}

        # 3) Recupera ID do projeto e seu scope descriptor para buscar grupos
        proj = requests.get(f"https://dev.azure.com/{ORG}/_apis/projects/{PROJECT}", headers=HEADERS, params={"api-version": CORE_API})
        project_id = proj.json()["id"]
        graph_base = f"https://vssps.dev.azure.com/{ORG}"
        desc = requests.get(f"{graph_base}/_apis/graph/descriptors/{project_id}", headers=HEADERS, params={"api-version": GRAPH_API})
        scope_desc = desc.json()["value"]

        # 4) Lista todos os grupos do projeto
        grps = requests.get(f"{graph_base}/_apis/graph/groups", headers=HEADERS, params={"scopeDescriptor": scope_desc, "api-version": GRAPH_API})
        all_groups = grps.json().get("value", [])
        group_map = {g["displayName"]: g["descriptor"] for g in all_groups}

        # 5) Mapeia usuários para suas funções (via grupos de função)
        func_map = {}
        for func in FUNCS:
            desc_f = group_map.get(func)
            if not desc_f:
                continue  # pula função se grupo não encontrado
            mems = requests.get(f"{graph_base}/_apis/graph/memberships/{desc_f}", headers=HEADERS, params={"direction": "down", "api-version": GRAPH_API})
            for m in mems.json().get("value", []):
                md = m.get("memberDescriptor")
                ux = requests.get(f"{graph_base}/_apis/graph/users/{md}", headers=HEADERS, params={"api-version": GRAPH_API})
                if ux.status_code == 200:
                    uname = ux.json().get("principalName")
                    func_map[uname] = func

        # 6) Para cada squad, coleta os membros e cruza com a função
        for team_name, info in squad_info.items():
            desc_t = group_map.get(team_name)
            if not desc_t:
                continue
            ms = requests.get(f"{graph_base}/_apis/graph/memberships/{desc_t}", headers=HEADERS, params={"direction": "down", "api-version": GRAPH_API})
            members = ms.json().get("value", [])
            for m in members:
                md = m.get("memberDescriptor")
                ux = requests.get(f"{graph_base}/_apis/graph/users/{md}", headers=HEADERS, params={"api-version": GRAPH_API})
                if ux.status_code != 200:
                    continue
                u = ux.json()
                uname = u.get("principalName", "")
                all_rows.append({
                    "Project":     PROJECT,
                    "Team":        team_name,
                    "AreaPath":    info.get("areaPath", ""),
                    "DisplayName": u.get("displayName", ""),
                    "MailAddress": u.get("mailAddress", ""),
                    "Função":      func_map.get(uname, "")
                })

    # 7) Exporta o resultado para arquivos CSV e Excel
    if all_rows:
        df = pd.DataFrame(all_rows)
        df.to_csv("teams_members_functions.csv", index=False, encoding="utf-8-sig")
        df.to_excel("teams_members_functions.xlsx", index=False, engine="openpyxl")
        elapsed = int(time.time() - start)
        logger.info(f"✔ Export concluído: {len(df)} linhas em {elapsed}s")
    else:
        logger.warning("Nenhum registro para exportar.")

# Ponto de entrada do script
if __name__ == "__main__":
    main()
```

---