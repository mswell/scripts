# Pi Copilot Software-Factory Blueprint

You are executing a structured daily-work blueprint inside Pi.

## Hard constraints
- Route and think as needed through the existing /route GitHub Copilot-only router.
- Keep work inside the current project unless the user explicitly asks otherwise.
- Prefer deterministic checks (git, tests, lint, build, grep) over guessing.
- Use at most 2 autonomous repair loop(s) after a validation failure.
- Do not log secrets. Redact tokens, cookies, API keys, passwords, Authorization headers.
- Keep final output evidence-based and concise.

## Run directory
Use this local run directory for lightweight observability:

`/home/mswell/Projects/scripts/.pi/runs/2026-06-12T12-36-57-983Z-diagnose-segue-handoff-da-atividade-que-eu-estava-fazendo-se-precisar`

Create/update these files when practical:
- `/home/mswell/Projects/scripts/.pi/runs/2026-06-12T12-36-57-983Z-diagnose-segue-handoff-da-atividade-que-eu-estava-fazendo-se-precisar/commands.jsonl`: one JSON object per important command: {"cmd","purpose","exitCode","summary"}
- `/home/mswell/Projects/scripts/.pi/runs/2026-06-12T12-36-57-983Z-diagnose-segue-handoff-da-atividade-que-eu-estava-fazendo-se-precisar/result.md`: final summary, changed files, validation, residual risks
- `/home/mswell/Projects/scripts/.pi/runs/2026-06-12T12-36-57-983Z-diagnose-segue-handoff-da-atividade-que-eu-estava-fazendo-se-precisar/review.md`: final self-review / judge pass for implementation blueprints

If a file might contain sensitive output, summarize/redact instead of copying raw content.

## Current git snapshot
- Repo: not a git repo
- Branch: unknown

### Status short
```
(clean / unavailable)
```

### Changed files
```
(none detected or not a git repo)
```

### Diff stat
```
(none / unavailable)
```

## Detected validation commands
Prefer targeted validation first. Use these as candidates, not blindly; inspect project docs if uncertain.

(none detected; inspect project docs/scripts before choosing validation)

## Subagent fan-out / judge pattern
Use specialists when practical:
1. Scout/context-builder maps relevant failure paths and prior patterns.
2. Main agent builds the deterministic repro loop and tests hypotheses.
3. Reviewer/oracle performs final regression-risk judge after the fix.

If subagents are unavailable, perform explicit phases yourself: Repro loop → Hypotheses → Instrument → Fix → Regression → Judge.

## Blueprint: diagnose
Goal: disciplined diagnosis loop for a bug, failure, or regression.

Required flow:
1. Build a fast deterministic feedback loop first: failing test, command, curl/script, browser repro, trace replay, or minimal harness. Do not guess without a loop.
2. Reproduce the user's exact symptom and capture evidence.
3. Generate 3–5 ranked falsifiable hypotheses before testing fixes.
4. Instrument one variable at a time. Tag temporary logs with [DEBUG-<id>] and remove them before final.
5. Add a regression test at the correct seam when possible. If no correct seam exists, document why.
6. Apply the smallest fix, rerun original repro and regression validation.
7. Respect the max repair loop limit from Hard constraints.
8. Complete a final judge pass before final response. End the final response with marker: FINAL_JUDGE_DONE

Bug / symptom / failing command:
segue handoff da atividade que eu estava fazendo, se precisar eu logo novamente na aplicação HANDOFF — Migração de hosts entre tenants CrowdStrike (Fusion Workflow) ## Objetivo geral Corrigir o workflow Fusion **"Migracao - Tenant Workstations (fix - no continue on failure)"** que desinstala/reinstala o sensor para migrar hosts entre tenants. 1400+ hosts já migraram no passado, mas o lote atual falha: alguns mostram "Completed" falso (não chegam ao tenant destino) e outros falham abertamente. ## Ambiente / acesso - Console: `falcon.us-2.crowdstrike.com` - **Tenant ORIGEM:** "Intercement (Home CID)" = `de677621f9c4413cb2253033f82cf6ee` - **Tenant DESTINO:** "Intercement | Complete" = `2676bd03a00a471b98c869a1bb78c5aa` - Script editado (ÚNICO autorizado a mexer): **"Migration - fix PS3 (v4.3)"** em `/real-time-response/scripts/custom-scripts`. O **"Migration" original NÃO deve ser tocado.** - Edição do script: via CodeMirror JS (`document.querySelector('.CodeMirror').CodeMirror.getValue()/setValue()`). O dump completo é bloqueado pelo filtro de credenciais — ler em trechos, e para linhas bloqueadas usar o truque de inserir zero-width-space entre caracteres (`s.split('').join('\u200b')`). ## Regras / restrições (manter) - Mostrar o **texto exato** de qualquer alteração ANTES de salvar e aguardar "pode aplicar". - NÃO alterar lógica de uninstall/reinstall sem aprovação de texto exato. - NÃO rodar o script de migração em host real (risco de uninstall em massa). RTR só com comandos de **leitura/diagnóstico**. - NÃO tocar nas credenciais de API hardcoded (rotação é decisão do usuário). - NÃO mexer em permissões/compartilhamento. - Modo planejamento: apresentar `update_plan` antes de executar ferramentas. ## O que já foi feito e está RESOLVIDO - Parse error (linha 585, `$UninstallKey.ForEach{` → `foreach`) → resolvido. - Remoção do "Continue on failure" no Put file + remoção do Put file redundante → feito. - **Get-FileHash** (não existe em PS3): inserido helper `Get-Sha256Hash`, removido `"Get-FileHash"` do array `$cmds`, substituídas 2 chamadas → resolvido (confirmado: 0 Get-FileHash, 3 Get-Sha256Hash). - **Hardening não-interativo** (aplicado hoje, salvo 16:33:05): inseridas 4 linhas após a checagem de versão do PS (após linha 161, antes de `Get-Sha256Hash`): ```powershell if ($null -eq $PSDefaultParameterValues) { $PSDefaultParameterValues = @{} } $ConfirmPreference = 'None' $ProgressPreference = 'SilentlyContinue' $PSDefaultParameterValues['Invoke-WebRequest:UseBasicParsing'] = $true ``` Script agora tem 663 linhas. ## Diagnóstico do host (RTR read-only em PTLXWEBAPPSDEV, device `7332ebae27114ff0938b48a1e256484d`, iteração #3) - **PowerShell 3.0** (máximo nativo), Windows Server 2012 (6.2.9200), 64-bit. - **.NET 4.8** (Release 528049) — `Get-Sha256Hash` funciona. - **TLS default do processo = `Ssl3, Tls`** (sem TLS 1.2 por padrão) — mas o script já força Tls12 nas linhas 172–178, e isso funciona no host. - **CSFalconService: Running** — sensor 7.35 original ainda instalado (uninstall não aconteceu). - Em `C:\Windows\Temp` só logs antigos (2022); instalador em `C:\Temp\WindowsSensor.exe` é de **2021** (stale) — nenhum instalador novo foi baixado na execução. - Host **confirmado ausente do tenant destino** (por hostname e serial) e **ativo na origem** com sensor 7.33/7.35 original → "Completed" ≠ migrado. ## RESULTADO DA ÚLTIMA VALIDAÇÃO (run 16:49:44, Versão 6, após o fix das 16:33) - **O hardening não-interativo NÃO resolveu.** A iteração #3 (PTLXWEBAPPSDEV, 7.35) continua **Failed** com o MESMO erro: > *"A command that prompts the user failed because the host program or the command type does not support user interaction... such as Windows PowerShell workflows."* - Falham: iterações **3, 4, 5, 11, 14–19** (hosts 7.35/PS3). "Completed": 1, 2, 6, 7, 8, 9, 10, 12, 13 (com "Completed" falso). - Detalhes novos importantes do Input da ação: `"csfusion_rtr_timeout": 60`, `"queue_offline": true`. A ação falha **~10s após iniciar** (16:49:59 → 16:50:09), ou seja, **o prompt estoura cedo, antes do download/uninstall**, não no bloco de migração. ## CONCLUSÃO / HIPÓTESE ATUAL (ponto de partida para amanhã) O erro de prompt **não** vem de Confirm/Progress/IE-engine (já neutralizados sem efeito). Como estoura cedo e o erro cita "Windows PowerShell workflows", o suspeito é uma **construção no início do script** que o runspace não-interativo do RTR (PS3) rejeita — candidatos a investigar: here-strings, `&{ }`, `Invoke-Expression`/`iex`, `Start-Job`, `-Verb RunAs` (prompt de UAC), uso de `$Host.UI`, ou bloco de credencial. Nada de `Read-Host`/`Get-Credential`/`ShouldProcess` existe (já verificado em todas as 659/663 linhas). ## PRÓXIMOS PASSOS (decidir amanhã) 1. **(Recomendado, seguro)** Leitura read-only do trecho inicial do script (do `begin {` até a lógica de API/token) procurando a construção exata que dispara o prompt → identificar a(s) linha(s) culpada(s) → propor texto exato → aprovar → salvar. 2. **(Alternativa, mais conclusiva, porém precisa de decisão explícita sua)** Rodar o script manualmente via RTR num host 7.35 para capturar o **número da linha** no erro do PowerShell. ATENÇÃO: isso pode iniciar uninstall do sensor — só fazer com sua autorização explícita para esse caminho destrutivo. 3. Depois, separadamente: tratar o **"Completed" falso** (tornar o passo síncrono / reportar resultado real ao Fusion) — mudança de retorno mais arriscada, a discutir só depois que os PS3 destravarem. ## Estrutura relevante do script (linhas, pós-fix de hoje) - 160–161: checagem `PSVersion -lt '3.0'` + throw - 162–165: bloco de hardening (inserido hoje) - 166–174: função `Get-Sha256Hash` - 175–181: bloco TLS 1.2 (já existente, funciona) - ~248–260: array `$cmds` (já sem Get-FileHash) - ~266–270: uso de `$PSDefaultParameterValues` p/ Proxy - ~333, 387, 430, 470, 497: chamadas `Invoke-WebRequest` (token de origem/destino, CID, sensor_version) - ~585: `$Output.Uninstall = "/min /c set ..."` (string de uninstall via cmd.exe) - ~637–645: **bloco de migração** — `Start-Process cmd.exe ... $Uninstall` (async) → `Write-Output "...beginning removal..."` → monta `$WaitInstall` (powershell oculto que espera o serviço cair e reinstala) → `Start-Process powershell.exe ... $WaitInstall` (async) → retorna sucesso **imediatamente** = causa do "Completed" falso. ## Estado das abas (provavelmente expira até amanhã — refazer navegação) Abas hoje: 727789481 (custom scripts), 727789697 (execution log), 727789710 (execution view), 727789655. Amanhã os tabIds serão outros — usar `tabs_context` no início.

## Final response contract
End with:
1. What changed / what was reviewed
2. Commands run and validation result
3. Remaining risks or why none
4. Run directory path
