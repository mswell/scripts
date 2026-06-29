# Documentação Completa — Migração de Hosts CrowdStrike entre Tenants
**Projeto:** scripts  
**Data:** 2026-06-12  
**Responsável:** wellingtons@intercement.com  
**Ambiente:** falcon.us-2.crowdstrike.com

---

## 1. OBJETIVO

Corrigir o workflow Fusion **"Migracao - Tenant Workstations (fix - no continue on failure)"** que desinstala e reinstala o sensor CrowdStrike para migrar hosts entre tenants.

- **Tenant ORIGEM:** Intercement (Home CID) — `de677621f9c4413cb2253033f82cf6ee`
- **Tenant DESTINO:** Intercement | Complete — `2676bd03a00a471b98c869a1bb78c5aa`
- **Script autorizado:** `Migration - fix PS3 (v4.3)` em `/real-time-response/scripts/custom-scripts`
- **Script original (NÃO mexer):** `Migration`

---

## 2. CONTEXTO INICIAL

- 1400+ hosts já migraram com sucesso no passado.
- Lote atual falhava: alguns davam "Completed" falso (não chegavam ao tenant destino) e outros falhavam abertamente.
- Problema identificado: script herdado incompatível com PowerShell 3.0 / Windows Server 2012 / .NET antigo.

---

## 3. DIAGNÓSTICO REALIZADO (passo a passo)

### 3.1 Erro inicial (antes de qualquer patch)

Todas as iterações PS3 falhavam com:

```text
A command that prompts the user failed because the host program or the command type does not support user interaction.
Try a host program that supports user interaction, such as the Windows PowerShell Console or Windows PowerShell ISE,
and remove prompt-related commands from command types that do not support user interaction, such as Windows PowerShell workflows.
```

- Falha ocorria ~10 segundos após iniciar a ação RTR.
- Antes do download/uninstall (ou seja, o script nem chegava à lógica de migração).

### 3.2 Hipótese confirmada

O script usava `Write-Host` nos blocos de tratamento de erro do token OAuth. Em contexto RTR/Fusion (não-interativo), `Write-Host` tenta escrever na UI do host PowerShell, que não existe → erro de prompt.

---

## 4. PATCHES APLICADOS

### PATCH 1 — Write-Host → throw (script)

**Arquivo:** `Migration - fix PS3 (v4.3)`

Substituídos dois blocos que usavam `Write-Host ... ; break` ao falhar obtenção do token OAuth:

```powershell
# ANTES (bloco token origem):
if ($SrcToken.StatusCode -ne 201) {
    if (!$SrcToken.Headers) {
        Write-Host "Unable to request token. Please check API credentials or connectivity. Current response is:`n$($SrcToken)"
        break

# DEPOIS:
if ($SrcToken.StatusCode -ne 201) {
    if (!$SrcToken.Headers) {
        throw "Unable to request token from source cloud $($FromCloud). Please check API credentials, proxy, TLS, DNS, or connectivity. Current response is: $($SrcToken)"
```

```powershell
# ANTES (bloco token destino):
if ($DstToken.StatusCode -ne 201) {
    if (!$DstToken.Headers) {
        Write-Host "Unable to request token. Please check API credentials or connectivity. Current response is:`n$($DstToken)"
        break

# DEPOIS:
if ($DstToken.StatusCode -ne 201) {
    if (!$DstToken.Headers) {
        throw "Unable to request token from destination cloud $($ToCloud). Please check API credentials, proxy, TLS, DNS, or connectivity. Current response is: $($DstToken)"
```

**Resultado:** Erro genérico de prompt interativo desapareceu. Novo erro real exposto:

```text
System.ArgumentException: The 'accept' header must be modified using the appropriate property or method.
Parameter name: name
```

---

### PATCH 2 — Headers compatíveis com PowerShell 3 (script)

**Arquivo:** `Migration - fix PS3 (v4.3)`

PowerShell 3 / .NET antigo não permite headers restritos (`Accept`, `Content-Type`) dentro do hashtable `Headers` do `Invoke-WebRequest`.

**Foram ajustados 7 blocos `$Param` de Invoke-WebRequest:**

| Bloco | Mudança |
|-------|---------|
| Token OAuth origem | Removido `Headers` com `accept`/`content-type`; adicionado `ContentType = 'application/x-www-form-urlencoded'` top-level |
| Token OAuth destino | Idem |
| GET CID destino | Removido `accept`/`content-type` de `Header`; padronizado para `Headers` com só `Authorization` |
| GET sensor update policy | Idem |
| GET lista de installers | Idem |
| GET download installer | Idem |
| POST reveal-uninstall-token | Removido `accept`/`content-type` de `Headers`; adicionado `ContentType = 'application/json'` top-level |

**Validação pós-save (CodeMirror):**

| Métrica | Antes | Depois |
|---------|-------|--------|
| `accept =` (dentro de headers) | 7 | **0** |
| `'content-type' =` (dentro de headers) | 7 | **0** |
| `ContentType =` (top-level) | 0 | **3** |
| `authorization =` (minúsculo) | 5 | **0** |
| `Authorization =` (capitalizado) | 0 | **5** |
| `Header =` (singular) | 4 | **0** |
| `Headers =` (plural) | 3 | **5** |
| `Write-Host` | 0 | **0** |
| Linhas do script | 661 | **646** |

---

### PATCH 3 — Timeout RTR de 60 para 300 (workflow)

**Workflow:** `Migracao - Tenant Workstations (fix - no continue on failure)`  
**Ação:** `Migration - fix PS3 (v4.3)`  
**Campo:** `RTR Timeout`  
**Valor:** `60 → 300`  
**Publicado como:** versão 7  
**Data:** Jun. 12, 2026 10:52:46

---

## 5. HISTÓRICO DE EXECUÇÕES

| Execução | Versão | Status | Completed | Failed | Erro principal |
|----------|--------|--------|-----------|--------|----------------|
| Jun. 1, 16:49 | v6 | Failed | 9 | 10 | Prompt interativo (Write-Host) |
| Jun. 12, 10:17 | v6 | Failed | 13 | 8 | accept header restrito PS3 |
| Jun. 12, 10:37 | v6 | Failed | 13 | 8 | Execution timeout (csfusion_rtr_timeout=60) |
| **Jun. 12, 11:01** | **v7** | **Failed** | **14** | **7** | **Conectividade HTTPS / timeout persistente** |

---

## 6. RESULTADO FINAL CONFIRMADO

### Execução chave: `/executions/e4ae2e0860f988b91d58433ce7e9ead2`

- **Início:** Jun. 12, 2026 11:01:15
- **Fim:** Jun. 12, 2026 11:06:44
- **Duração:** 5m 28s
- **Total:** 21 hosts

### ✅ Completed (14 hosts) — **CONFIRMADO MIGRADO pelo usuário**

```text
Iterações: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 13, 19, 21
```

Output de exemplo (iteração #3, PTLXWEBAPPSDEV):

```text
[3676] 'cmd' beginning removal; sensor will become unresponsive...
```

### ❌ Failed (7 hosts) — Dois padrões distintos

#### Padrão A — Conectividade HTTPS bloqueada (6 hosts estimados)

Iterações: **14, 15, 16, 17, 18, 20**

Exemplos confirmados:

| Host | Device ID | IP API CrowdStrike bloqueado |
|------|-----------|------------------------------|
| BRCAFGRD01 | `5a3477d8845b411381b41867b8820e8a` | `50.112.127.4:443` |
| CAFSHI03 | `256b3feb0b0f4f9ab7ff74a78332ad2b` | `50.112.111.36:443` |

Erro:

```text
Unable to request token from source cloud us-2...
System.Net.WebException: Unable to connect to the remote server
System.Net.Sockets.SocketException: A connection attempt failed because the connected party did not properly respond after a period of time... 50.112.xxx.xxx:443
```

**Causa raiz:** Bloqueio de saída HTTPS/443 do endpoint para a API CrowdStrike (`api.us-2.crowdstrike.com`). Pode ser firewall local, proxy não configurado, rota de rede do site, ou allowlist incompleta.

#### Padrão B — Timeout persistente (1 host)

| Host | Device ID | Erro |
|------|-----------|------|
| BRSPASTR01 | `10bae967c33f4354b5d65743285cd8b3` | `Execution timeout exceeded` (mesmo com 300s) |

**Causa raiz:** A ser investigada. Pode ser rede lenta/pendurada sem recusar, proxy, download demorado, ou problema específico desse host.

---

## 7. ESTADO ATUAL DO SCRIPT

### Versão atual: v4.3 (com todos os patches aplicados)

| Item | Status |
|------|--------|
| Parse error `$UninstallKey.ForEach{` | ✅ Resolvido (sessão anterior) |
| Get-FileHash → Get-Sha256Hash | ✅ Resolvido (sessão anterior) |
| Write-Host → throw | ✅ Resolvido (Jun 12) |
| Headers PS3 (accept/content-type restritos) | ✅ Resolvido (Jun 12) |
| Hardening não-interativo ($ConfirmPreference etc.) | ✅ Mantido (inserido Jun 11) |
| **"Completed" falso (Start-Process async)** | ⚠️ **Pendente** — script retorna imediatamente após disparar cmd.exe, sem aguardar uninstall/reinstall terminar |

---

## 8. PENDÊNCIAS PARA RETOMAR

### 8.1 Hosts que falharam por conectividade (Padrão A)

**Diagnóstico necesário (RTR read-only) em BRCAFGRD01 / CAFSHI03 e similares:**

```powershell
# DNS
[System.Net.Dns]::GetHostAddresses('api.us-2.crowdstrike.com')

# Proxy WinHTTP
& cmd.exe /c 'netsh winhttp show proxy'

# TLS disponível no processo
[Net.ServicePointManager]::SecurityProtocol

# Teste TCP 443 compatível com PS3 (sem Test-NetConnection)
try {
  $tcp = New-Object System.Net.Sockets.TcpClient
  $tcp.Connect('api.us-2.crowdstrike.com', 443)
  "TCP 443: OK"
  $tcp.Close()
} catch {
  "TCP 443 FAIL: $_"
}
```

**Solução esperada:**
- Se DNS falhar: problema de resolução (DNS corporativo / split-DNS)
- Se TCP 443 falhar: firewall/rota bloqueando saída para IPs da AWS us-west-2
- Se proxy estiver configurado: passar `$Proxy` para o script com o proxy do site
- Se TLS 1.0/1.1 apenas: .NET antigo sem TLS 1.2 habilitado (improvável pois script já força Tls12)

**IPs CrowdStrike API us-2 vistos nos logs:**
```text
50.112.127.4:443
50.112.111.36:443
```

### 8.2 Host BRSPASTR01 (timeout >300s)

- Fazer RTR read-only para diagnosticar se é rede pendurada ou lentidão extrema
- Considerar rodar o script manualmente via RTR direto (fora do Fusion) para capturar número de linha do erro

### 8.3 "Completed" falso (Start-Process assíncrono)

O script termina imediatamente após disparar o `cmd.exe` com o uninstall. O Fusion marca `Completed` antes de saber se uninstall/reinstall terminou. Correção futura: tornar o processo síncrono (Wait-Process) ou adicionar etapa de verificação pós-migração.

**ATENÇÃO:** Qualquer mudança nesse bloco mexe na lógica de uninstall/reinstall — precisa de aprovação explícita com texto exato antes de salvar.

---

## 9. REGRAS QUE DEVEM SER MANTIDAS

- Mostrar **texto exato** de qualquer alteração ANTES de salvar e aguardar "pode aplicar".
- **NÃO** alterar lógica de uninstall/reinstall sem aprovação de texto exato.
- **NÃO** rodar o script de migração em host real via RTR avulso (risco de uninstall em massa). RTR somente com comandos de leitura/diagnóstico.
- **NÃO** tocar nas credenciais de API hardcoded (rotação é decisão do usuário).
- **NÃO** mexer em permissões/compartilhamento.
- **NÃO** tocar no script `Migration` original.

---

## 10. RUN DIRECTORY

```text
/home/mswell/Projects/scripts/.pi/runs/2026-06-12T12-36-57-983Z-diagnose-segue-handoff-da-atividade-que-eu-estava-fazendo-se-precisar/
```

Arquivos relevantes:
- `commands.jsonl` — todos os comandos executados com resultado
- `result.md` — este arquivo
- `review.md` — judge passes
