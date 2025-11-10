---
title: Security environment variables
description: Configure authentication and environment variable access in self-hosted n8n instance.
contentType: reference
tags:
  - environment variables
hide:
  - toc
  - tags
---

# Security environment variables

--8<-- "_snippets/self-hosting/file-based-configuration.md"

| Variable | Type  | Default  | Description |
| :------- | :---- | :------- | :---------- |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | Boolean | `false` | Whether to allow users to access environment variables in expressions and the Code node (false) or not (true). |
| `N8N_BLOCK_FILE_ACCESS_TO_N8N_FILES` | Boolean | `true` | Set to `true` to block access to all files in the `.n8n` directory and user defined configuration files. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Boolean | `false` | Set to `true` to try to set 0600 permissions for the settings file, giving only the owner read and write access. |
| `N8N_RESTRICT_FILE_ACCESS_TO` | String |  | Limits access to files in these directories. Provide multiple files as a colon-separated list ("`:`"). |
| `N8N_SECURITY_AUDIT_DAYS_ABANDONED_WORKFLOW` | Number | 90 | Number of days to consider a workflow abandoned if it's not executed. |
| `N8N_SECURE_COOKIE` | Boolean | `true` | Ensures that cookies are only sent over HTTPS, enhancing security.|
| `N8N_SAMESITE_COOKIE` | Enum string: `strict`, `lax`, `none` | `lax` | Controls cross-site cookie behavior ([learn more](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite)):<ul><li>`strict`: Sent only for first-party requests.</li><li>`lax` (default): Sent with top-level navigation requests.</li><li>`none`: Sent in all contexts (requires HTTPS).</li></ul> |
| `N8N_GIT_NODE_DISABLE_BARE_REPOS` | Boolean | `false` | Set to `true` to prevent the [Git node](/integrations/builtin/core-nodes/n8n-nodes-base.git.md) from working with bare repositories, enhancing security. |

## 🧩 Proposta de Contribuição – Documentação Oficial n8n

**Título:** Reset de senha no n8n Self-Hosted via EasyPanel (Hostinger) – Método rápido, seguro e sem perda de dados
**Autor:** [Davi – LeadPulse Analytics](https://leadpulseanalytics.cloud)
**Data:** 09/11/2025

---

### 🧠 Contexto

Durante a administração de instâncias **n8n self-hosted** em provedores como **Hostinger**, **Ploi**, **EasyPanel** ou **CapRover**, pode ocorrer perda de acesso ao painel administrativo devido a senha esquecida, falhas de sincronização de variáveis de ambiente (`N8N_BASIC_AUTH_*`) ou conflitos entre o sistema de autenticação “User Management” e o “Basic Auth”.

As soluções mais encontradas na comunidade envolvem:

* exclusão do volume `~/.n8n`;
* reset completo do container Docker;
* ou alteração manual de variáveis de autenticação.

Esses métodos, no entanto, **podem causar perda de dados ou exigir reconfiguração completa**.

A seguir, apresentamos o **método mais simples, direto e não destrutivo**, validado em ambiente de produção real, hospedado na Hostinger VPS.

---

### ⚙️ Solução – Reset não destrutivo via Console

**Cenário de teste:**

* VPS Hostinger com Docker + EasyPanel
* Instância `n8nio/n8n:latest`
* Autenticação via *User Management* habilitada

---

#### 🔧 Passo a passo

1. Acesse o **painel EasyPanel** da sua instância n8n.

2. Clique em **Console** (terminal embutido do container).

3. Execute o seguinte comando:

   ```bash
   n8n user-management:reset
   ```

4. Aguarde a mensagem de sucesso no log:

   ```
   User management reset successfully.
   ```

5. Atualize a página do editor n8n:

   ```
   https://seudominio.com
   ```

6. Crie o **novo usuário administrador** normalmente.

---

#### ✅ Resultado

* Todos os **workflows, credenciais, variáveis e conexões** são preservados.
* Apenas o **usuário e senha de acesso** são redefinidos.
* Nenhum container precisa ser reiniciado ou recriado.
* Tempo total do procedimento: **menos de 1 minuto**.

---

#### 🧩 Observações técnicas

* O comando `n8n user-management:reset` atua sobre o arquivo `user-management.sqlite`, recriando as entradas administrativas sem afetar o banco principal de workflows (`database.sqlite`).
* Pode ser executado em qualquer ambiente Docker-based que tenha acesso ao shell do container (EasyPanel, Portainer, CapRover, etc.).
* Ideal para instâncias que apresentam falha de login mesmo com `N8N_BASIC_AUTH_ACTIVE=true`.

---

### 💡 Conclusão

Esse método é atualmente o **mais simples e seguro** para restaurar o acesso administrativo ao n8n em ambientes self-hosted.
Foi validado pela equipe da **LeadPulse Analytics**, durante auditoria e restauração de um ambiente produtivo com workflows complexos de automação conversacional.

---

### ✍️ Créditos

> **Autor:** Davi — *Sócio administrador e engenheiro de automação LeadPulse Analytics*
> **Contribuição:** Simplificação do processo de recuperação de acesso no n8n Self-hosted.
> **Contato:** [https://leadpulseanalytics.cloud](https://leadpulseanalytics.cloud)

---

### 🧩 Sugestão de local para inserção na documentação oficial

**Arquivo alvo:**
`/docs/hosting/configuration/environment-variables/security.mdx`

**Seção sugerida:**
Adicionar novo subtítulo após *"Resetting credentials and authentication issues"*:

> #### Reset de senha no n8n Self-Hosted (Hostinger / EasyPanel)
>
> Caso perca o acesso ao painel de autenticação do n8n, execute o comando abaixo no console do container:
>
> ```bash
> n8n user-management:reset
> ```
>
> Isso redefinirá apenas o acesso administrativo, preservando todos os dados e workflows.
