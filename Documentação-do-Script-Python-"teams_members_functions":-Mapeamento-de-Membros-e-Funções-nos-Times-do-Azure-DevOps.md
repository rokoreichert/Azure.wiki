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
5. **Mapeia membros das funções definidas em **``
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

[Código completo inserido anteriormente]

---

## Melhorias Futuras

- Suporte a argumentos via `argparse`
- Logging mais detalhado por arquivo externo
- Exportação para banco de dados ou JSON
- Agrupamento por função ou squad com relatórios resumidos

---

## Conclusão

Esse script é essencial para documentar a composição dos squads e entender o papel de cada membro dentro dos projetos no Azure DevOps. Ele permite visibilidade clara das equipes, e pode ser integrado a pipelines de BI ou governança.

⚠️ **Importante:** lembre-se de manter os grupos de função atualizados no Azure DevOps e garantir que os usuários estejam corretamente vinculados tanto aos times quanto às funções desejadas.

