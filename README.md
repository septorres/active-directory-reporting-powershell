# Active Directory Reporting (PowerShell)

![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE?logo=powershell&logoColor=white) ![Active Directory](https://img.shields.io/badge/Active%20Directory-read--only-0078D4?logo=microsoft&logoColor=white)

**O problema:** auditar quem existe em cada OU, quais contas estão desativadas e quem acumula grupos demais é uma tarefa recorrente na administração de AD. Feita na mão pelo console, é lenta e difícil de repetir.

**A solução:** scripts PowerShell parametrizados que consultam o AD em **modo somente leitura** e geram relatórios CSV com data e hora, prontos para revisão ou auditoria.

## Scripts

| Script | O que faz |
|---|---|
| `scripts/Get-AdUserReport.ps1` | Lista usuários de uma OU (opcionalmente incluindo desativados) com conta, nome, departamento, status e nº de grupos diretos |
| `scripts/Get-AdGroupAudit.ps1` | Identifica usuários com uma quantidade mínima de grupos diretos, útil para revisar excesso de permissões |

Exemplo de saída (fictícia): [`samples/example-output.csv`](samples/example-output.csv)

## Como executar

```powershell
# Relatório de usuários ativos de uma OU
.\scripts\Get-AdUserReport.ps1 -SearchBase 'OU=People,DC=example,DC=local'

# Incluindo contas desativadas
.\scripts\Get-AdUserReport.ps1 -SearchBase 'OU=People,DC=example,DC=local' -IncludeDisabled

# Usuários com 2 ou mais grupos diretos
.\scripts\Get-AdGroupAudit.ps1 -SearchBase 'OU=People,DC=example,DC=local' -MinimumDirectGroups 2
```

Os CSVs são gravados em `output/`, com data e hora no nome do arquivo.

**Requisitos:** Windows PowerShell 5.1 com o módulo `ActiveDirectory` (RSAT), permissão de leitura num AD autorizado e uma OU válida em `-SearchBase`.

## Decisões de segurança

- **Somente leitura.** Os scripts não desativam contas, não alteram grupos e não enviam e-mails. Rotinas que modificavam o ambiente ficaram de fora desta versão pública, de propósito.
- **Sem dados reais.** OUs e saídas de exemplo são genéricas.
- **Dados pessoais.** Em um AD real, os relatórios contêm dados pessoais: proteja, retenha e descarte os CSVs conforme a política da organização.

## Limitações conhecidas

- `MemberOf` mostra apenas grupos **diretos**: não resolve grupos aninhados e pode não incluir o grupo primário, então não representa todas as permissões efetivas.

## Origem

Baseado em rotinas de relatório e auditoria de AD com que trabalhei em 2023. Reescrito e simplificado em 2026 como demonstração pública, com parâmetros genéricos, sem código nem dados do ambiente corporativo original.

---

<sub>Fernando Torres · [ftorres.pages.dev](https://ftorres.pages.dev/) · [LinkedIn](https://www.linkedin.com/in/fernandodetorres)</sub>
