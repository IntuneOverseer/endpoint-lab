# Endpoint Lab

**PT-BR** · [English below](#english)

Simulador de administração de endpoints e identidade (**Intune, Microsoft Entra ID, Exchange Online, SharePoint Online, Teams, Purview (DLP) e Azure básico, com um Terminal PowerShell simulado por portal e telas manuais em Teams e Purview**), em **um único arquivo HTML**. Roda direto no navegador, sem instalação, sem servidor e sem conta. Todos os dados são **fictícios** e ficam salvos só no seu navegador.

> **Projeto para estudo e demonstração.** Não é produto Microsoft e não administra nenhum ambiente real.

<p align="center"><a href="https://intuneoverseer.github.io/endpoint-lab/"><img src="img/clique-aqui-pt-v2.4.0.png" alt="Clique aqui para ver como o simulador funciona" width="100%"></a></p>

## Veja o simulador

<table>
<tr>
<td width="50%" valign="top"><img src="img/1-intune-dashboard-v2.4.0.png" alt="Início do portal Intune: dispositivos, conformidade e atalhos de demonstração"><br><sub>Início do portal Intune: dispositivos, conformidade e atalhos de demonstração</sub></td>
<td width="50%" valign="top"><img src="img/2-device-context-v2.4.0.png" alt="Dispositivo com ações, aplicativos, scripts e KBs"><br><sub>Dispositivo com ações, aplicativos, scripts e KBs</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="img/3-conditional-access-v2.4.0.png" alt="Acesso condicional com simulador What If"><br><sub>Acesso condicional com simulador What If</sub></td>
<td width="50%" valign="top"><img src="img/4-mfa-methods-v2.4.0.png" alt="Entra ID: aparelhos e métodos de MFA, com histórico antes/depois"><br><sub>Entra ID: aparelhos e métodos de MFA, com histórico antes/depois</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="img/5-azure-vms-v2.4.0.png" alt="Azure básico: máquinas virtuais, iniciar, parar e desalocar"><br><sub>Azure básico: máquinas virtuais, iniciar, parar e desalocar</sub></td>
<td width="50%" valign="top"><img src="img/10-comandos-uteis-pt-v2.12.0.png" alt="Catálogo de 84 comandos úteis do dia a dia do administrador 365, com &quot;Abrir no terminal&quot;"><br><sub>Catálogo de 84 comandos úteis do dia a dia do administrador 365, com &quot;Abrir no terminal&quot;</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="img/6-caca-avancada-v2.6.0.png" alt="Caça avançada em KQL: processo que mais gera arquivos"><br><sub>Caça avançada: o processo que mais gera arquivos</sub></td>
<td width="50%" valign="top"><img src="img/7-servidor-cpu-v2.6.0.png" alt="Servidor com CPU alta: consumo cai depois da exclusão"><br><sub>Servidor: consumo do antivírus cai após a exclusão estreita</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="img/8-terminal-exchange-pt-v2.12.0.png" alt="Terminal PowerShell simulado: dar acesso total, incluir em grupo e conferir, alterando o simulador de verdade"><br><sub>Terminal PowerShell simulado: dar acesso total, incluir em grupo e conferir, alterando o simulador de verdade</sub></td>
<td width="50%" valign="top"><img src="img/9-terminal-conectar-pt-v2.12.0.png" alt="Guia &quot;Como conectar&quot; em Exchange, Compliance (DLP), Graph, SharePoint, OneDrive e Teams"><br><sub>Guia &quot;Como conectar&quot; em Exchange, Compliance (DLP), Graph, SharePoint, OneDrive e Teams</sub></td>
</tr>
</table>

## Por que existe

Montar um ambiente real de Intune, Entra ID e Azure para estudar ou ensaiar é **complexo e custa dinheiro**: licenças, tenant, dispositivos físicos ou máquinas virtuais, tempo de configuração e risco de mexer no que não deve. O Endpoint Lab nasceu dessa dificuldade: um simulador que reproduz as **principais funções de um administrador de endpoints** de forma visual e segura, sem custo e sem precisar subir nada. Ele mostra o essencial (não é uma cópia completa do produto) e serve para **estudantes e profissionais da área** treinarem, revisarem conceitos e apresentarem o raciocínio.

## Para quem

- **Estudantes** de infraestrutura e segurança que querem ver o fluxo antes de ter acesso a um tenant.
- **Profissionais** que querem revisar a plataforma, ensaiar um procedimento ou preparar uma entrevista.
- **Instrutores e equipes** que precisam de uma demonstração por compartilhamento de tela, sem risco para produção.

## Funções principais de administrador de endpoints

| Portal | O que você pratica |
| --- | --- |
| **Intune · Dispositivos** | Lista por plataforma (Windows, iOS/iPadOS, macOS, Android, Linux), conformidade, configuração, **ações de dispositivo** (sincronizar, reiniciar, renomear, retirar, apagar, Fresh Start, varredura Defender, girar chaves BitLocker, coletar diagnóstico), ações em massa e histórico de ações |
| **Intune · Scripts e remediações** | Assistentes passo a passo (Básico, Configurações, Escopo, Atribuições, Revisão), modelos prontos, verificação do script e agenda da remediação |
| **Intune · Atualizações do Windows** | Qualidade (B, D, OOB) x recurso, 24H2/25H2/26H2, KBs reais por mês, **anéis de atualização**, pacotes mensais (Patch Tuesday), liberação por anel |
| **Intune · Registro** | Windows Autopilot, perfis de implantação, página de status do registro, restrições |
| **Intune · Aplicativos, Grupos, Segurança** | Implantação de apps, grupos estáticos e dinâmicos, Defender (vulnerabilidades, exposição, recomendações) |
| **Defender · Antivírus e proteção** | **Exclusões** por caminho, extensão e processo (com aviso de risco e motivo obrigatório), **indicadores (IoC)** de arquivo, certificado, IP, URL e domínio com a **ordem de avaliação** do Defender, **regras de firewall** (limite de 150 por perfil, falha do perfil inteiro) |
| **Defender · Investigação** | **Caça avançada** com KQL (tabelas fictícias DeviceProcessEvents, DeviceFileEvents, DeviceNetworkEvents, DeviceLogonEvents, DeviceEvents, DeviceInfo), **pesquisa de entidades** (hash, IP, URL, conta, dispositivo), **analisador de desempenho** do antivírus e o cenário do **servidor com CPU alta** |
| **Entra ID · Usuários** | Redefinir senha, **revogar sessões**, **exigir novo registro de MFA**, bloquear login, **aparelhos e métodos de MFA** (Authenticator, telefone, chave de acesso, Temporary Access Pass), **redefinição completa**, histórico antes/depois, **licenças atribuídas** |
| **Entra ID · Acesso condicional** | Políticas (MFA, dispositivo conforme, bloqueio por local), estados Ativada/Somente relatório/Desativada e simulador **What If** ligado ao login simulado |
| **Entra ID · Funções e aplicativos** | Funções de administrador (atribuir e remover), registros de aplicativo (ID do cliente, segredos, permissões de API, consentimento do administrador) e aplicativos empresariais |
| **Entra ID · Logs** | Logs de entrada com códigos reais (50072, 50173, 53003, entre outros) e logs de auditoria |
| **Azure (básico)** | Grupos de recursos, máquinas virtuais (iniciar, parar, desalocar, excluir) e custo estimado |
| **Relatórios** | Executivos de Windows e Linux (PDF e CSV), gerados do estado da demonstração |
| **Pesquisa global e idioma** | Pesquisa já a partir da **primeira letra**, pelo texto exato que aparece na tela (sem diferenciar acento): usuários, dispositivos, grupos, aplicativos, scripts, remediações, políticas, perfis, Entra ID e Azure. O botão **EN** deixa **tudo** em inglês, inclusive os dados fictícios, os scripts de exemplo e as consultas KQL |

Os portais são **interligados**: o mesmo usuário aparece no Entra, no Intune e na pesquisa global; o estado de conformidade do dispositivo no Intune influencia o acesso condicional, e a ficha do usuário mostra funções, políticas aplicáveis, dispositivos, grupos e licenças.

## Como usar

1. Abra o site: https://intuneoverseer.github.io/endpoint-lab/
2. Ou baixe o `index.html` (ou o arquivo da página de Releases) e abra no Chrome ou Edge. Funciona offline.
3. Troque de portal pelo ícone de grade no canto superior esquerdo (Intune, Entra ID, Azure).
4. **Restaurar demonstração** (rodapé do menu lateral) volta tudo ao estado inicial.

## Roteiros de demonstração

**Dispositivos e atualizações (cerca de 10 minutos)**
1. Criar um **grupo** de dispositivos.
2. Fazer um **deploy** para esse grupo.
3. Criar o **anel de atualização**.
4. Em **KBs mensais**, validar e liberar o KB por anel.
5. Gerar o **relatório executivo** em PDF.

**Servidor com CPU alta (cerca de 10 minutos)**
1. Em **Segurança (Defender) > Desempenho do antivírus**, ver o alerta do servidor LAB-SRV-ARQ01 (CPU alta pelo antivírus).
2. Na **Caça avançada**, rodar as consultas 1 e 2 e achar o processo e a pasta que mais geram arquivos.
3. Em **Antivírus · Exclusões**, criar a exclusão de **caminho** mais estreita (a pasta de staging). Testar também um caminho perigoso, como `D:\`, e ler o aviso.
4. Voltar ao **Desempenho** e conferir que o consumo caiu.
5. **Contraprova:** remover a exclusão e ver o consumo subir de novo.
6. Em **Indicadores**, ver o falso positivo do LabInventario.exe e criar o indicador de permissão (isso resolve o bloqueio, não o consumo).

**Identidade (cerca de 10 minutos)**
1. No Entra ID, abrir um usuário sem MFA e **simular um login**: o acesso condicional pede o registro (50072).
2. **Registrar o Authenticator** e entrar de novo.
3. **Revogar sessões** e ver o erro 50173 no próximo login.
4. Criar uma política de acesso condicional em **Somente relatório** e testar no **What If**.
5. Usar **Redefinir por completo** num usuário (celular perdido) e conferir o antes/depois.

## Limites (leia)

- É um **simulador simplificado**: mostra as principais funções, não todas, e não reproduz a interface ou o comportamento completos dos serviços reais.
- Nenhuma ação toca em ambiente real; tudo acontece no seu navegador.
- Mensagens, códigos e fluxos foram baseados na documentação pública da Microsoft, mas **podem mudar**; confirme na documentação oficial antes de citar ou de agir em produção.
- Os caminhos de log citados nos assistentes de script devem ser conferidos em um dispositivo real.
- O consumo de CPU do servidor é um **modelo simplificado** para o exercício. O KQL é um subconjunto (where, project, extend, summarize, top, take, sort, count, distinct). A tabela real `DeviceFileEvents` não registra leitura de arquivos; o simulador usa criação e modificação como medida de carga.
- **Exclusão reduz a proteção.** Use só para resolver um problema específico e com o menor escopo possível.

## Aviso

Projeto independente e educacional. **Não é um produto Microsoft** e não tem afiliação, patrocínio ou endosso da Microsoft. Microsoft, Intune, Windows, Entra, Azure e Defender são marcas de seus respectivos proprietários e aparecem apenas para identificar as funções que o simulador demonstra. Todos os dispositivos, usuários, KBs de demonstração e números são fictícios. Os KBs reais da tela "Atualizações do Windows" servem de referência e vêm da documentação pública da Microsoft; confirme no site oficial antes de citar.

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).

## Autor

Desenvolvido por **KaLeK** (William Santos).

---

## English

Endpoint and identity administration simulator (**Intune, Microsoft Entra ID, Exchange Online, SharePoint Online, Teams, Purview (DLP) and basic Azure, with one simulated PowerShell terminal per portal and hands-on screens in Teams and Purview**) in **a single HTML file**. It runs straight in the browser: no install, no server, no account. All data is **fictitious** and stays only in your browser.

> **A project for study and demonstration.** Not a Microsoft product; it does not manage any real environment.

<p align="center"><a href="https://intuneoverseer.github.io/endpoint-lab/"><img src="img/clique-aqui-en-v2.4.0.png" alt="Click here to see how the simulator works" width="100%"></a></p>

### See the simulator

<table>
<tr>
<td width="50%" valign="top"><img src="img/1-intune-dashboard-v2.4.0.png" alt="Intune home: devices, compliance and demo shortcuts"><br><sub>Intune home: devices, compliance and demo shortcuts</sub></td>
<td width="50%" valign="top"><img src="img/2-device-context-v2.4.0.png" alt="Device page with actions, apps, scripts and KBs"><br><sub>Device page with actions, apps, scripts and KBs</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="img/3-conditional-access-v2.4.0.png" alt="Conditional Access with the What If simulator"><br><sub>Conditional Access with the What If simulator</sub></td>
<td width="50%" valign="top"><img src="img/4-mfa-methods-v2.4.0.png" alt="Entra ID: MFA devices and methods, with before/after history"><br><sub>Entra ID: MFA devices and methods, with before/after history</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="img/5-azure-vms-v2.4.0.png" alt="Basic Azure: virtual machines, start, stop and deallocate"><br><sub>Basic Azure: virtual machines, start, stop and deallocate</sub></td>
<td width="50%" valign="top"><img src="img/10-comandos-uteis-en-v2.12.0.png" alt="Catalog of 84 everyday Microsoft 365 admin commands, with &quot;Open in terminal&quot;"><br><sub>Catalog of 84 everyday Microsoft 365 admin commands, with &quot;Open in terminal&quot;</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="img/6-caca-avancada-v2.6.0.png" alt="Advanced hunting in KQL: the process generating the most files"><br><sub>Advanced hunting: the process generating the most files</sub></td>
<td width="50%" valign="top"><img src="img/7-servidor-cpu-v2.6.0.png" alt="Server with high CPU: usage drops after the exclusion"><br><sub>Server: antivirus usage drops after the narrow exclusion</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="img/8-terminal-exchange-en-v2.12.0.png" alt="Simulated PowerShell terminal: grant Full Access, add to a group and verify, changing the simulator for real"><br><sub>Simulated PowerShell terminal: grant Full Access, add to a group and verify, changing the simulator for real</sub></td>
<td width="50%" valign="top"><img src="img/9-terminal-conectar-en-v2.12.0.png" alt="&quot;How to connect&quot; guide for Exchange, Compliance (DLP), Graph, SharePoint, OneDrive and Teams"><br><sub>&quot;How to connect&quot; guide for Exchange, Compliance (DLP), Graph, SharePoint, OneDrive and Teams</sub></td>
</tr>
</table>

### Why it exists

Building a real Intune, Entra ID and Azure environment to study or rehearse is **complex and costs money**: licenses, a tenant, physical devices or virtual machines, setup time, and the risk of breaking something. Endpoint Lab was born from that difficulty: a simulator that reproduces the **main tasks of an endpoint administrator** visually and safely, at no cost and with nothing to deploy. It shows the essentials (it is not a full copy of the product) and helps **students and professionals** practice, review concepts and present their reasoning.

### Who it is for

- **Students** of infrastructure and security who want to see the flow before having access to a tenant.
- **Professionals** who want to review the platform, rehearse a procedure or prepare for an interview.
- **Trainers and teams** who need a screen-share demo with no risk to production.

### Main endpoint administrator functions

| Portal | What you practice |
| --- | --- |
| **Intune · Devices** | Lists by platform (Windows, iOS/iPadOS, macOS, Android, Linux), compliance, configuration, **device actions** (sync, restart, rename, retire, wipe, Fresh Start, Defender scan, rotate BitLocker keys, collect diagnostics), bulk actions and action history |
| **Intune · Scripts and remediations** | Step-by-step wizards (Basics, Settings, Scope, Assignments, Review), ready templates, script checker and remediation schedule |
| **Intune · Windows updates** | Quality (B, D, OOB) vs feature, 24H2/25H2/26H2, real KBs per month, **update rings**, monthly packages (Patch Tuesday), release by ring |
| **Intune · Enrollment** | Windows Autopilot, deployment profiles, enrollment status page, restrictions |
| **Intune · Apps, Groups, Security** | App deployment, static and dynamic groups, Defender (vulnerabilities, exposure, recommendations) |
| **Defender · Antivirus and protection** | **Exclusions** by path, extension and process (risk warning and required reason), **indicators (IoC)** for file, certificate, IP, URL and domain with Defender's **evaluation order**, **firewall rules** (150-rule limit per profile, whole-profile failure) |
| **Defender · Investigation** | **Advanced hunting** with KQL (fictitious tables DeviceProcessEvents, DeviceFileEvents, DeviceNetworkEvents, DeviceLogonEvents, DeviceEvents, DeviceInfo), **entity search** (hash, IP, URL, account, device), antivirus **performance analyzer** and the **server with high CPU** scenario |
| **Entra ID · Users** | Reset password, **revoke sessions**, **require MFA re-registration**, block sign-in, **MFA devices and methods** (Authenticator, phone, passkey, Temporary Access Pass), **full reset**, before/after history, **assigned licenses** |
| **Entra ID · Conditional Access** | Policies (MFA, compliant device, location block), On/Report-only/Off states and a **What If** simulator tied to the simulated sign-in |
| **Entra ID · Roles and apps** | Admin roles (assign and remove), app registrations (client ID, secrets, API permissions, admin consent) and enterprise applications |
| **Entra ID · Logs** | Sign-in logs with real codes (50072, 50173, 53003, among others) and audit logs |
| **Azure (basic)** | Resource groups, virtual machines (start, stop, deallocate, delete) and estimated cost |
| **Reports** | Windows and Linux executive reports (PDF and CSV) built from the demo state |
| **Global search and language** | Search starts at the **first letter** and matches the text exactly as shown on screen (accent-insensitive): users, devices, groups, apps, scripts, remediations, policies, profiles, Entra ID and Azure. The **EN** button puts **everything** in English, including the fictitious data, sample scripts and KQL queries |

The portals are **linked**: the same user appears in Entra, Intune and global search; device compliance in Intune affects Conditional Access, and the user page shows roles, applicable policies, devices, groups and licenses.

### How to use

1. Open the site: https://intuneoverseer.github.io/endpoint-lab/
2. Or download `index.html` (or the file from the Releases page) and open it in Chrome or Edge. It works offline.
3. Switch portals with the grid icon at the top left (Intune, Entra ID, Azure).
4. **Restore demo** (sidebar footer) resets everything to the initial state.

### Demo scripts

**Devices and updates (about 10 minutes)**
1. Create a device **group**.
2. Run a **deploy** to that group.
3. Create the **update ring**.
4. In **Monthly KBs**, validate and release the KB by ring.
5. Generate the **executive report** as PDF.

**Server with high CPU (about 10 minutes)**
1. In **Security (Defender) > Antivirus performance**, see the alert for server LAB-SRV-ARQ01 (high CPU from the antivirus).
2. In **Advanced hunting**, run queries 1 and 2 and find the process and folder that generate the most files.
3. In **Antivirus · Exclusions**, create the narrowest **path** exclusion (the staging folder). Also try a dangerous path such as `D:\` and read the warning.
4. Go back to **Performance** and check that usage dropped.
5. **Counter-proof:** remove the exclusion and watch usage climb again.
6. In **Indicators**, see the LabInventario.exe false positive and create the allow indicator (it fixes the block, not the CPU usage).

**Identity (about 10 minutes)**
1. In Entra ID, open a user without MFA and **simulate a sign-in**: Conditional Access asks for registration (50072).
2. **Register Authenticator** and sign in again.
3. **Revoke sessions** and see error 50173 on the next sign-in.
4. Create a Conditional Access policy in **Report-only** and test it in **What If**.
5. Use **Full reset** on a user (lost phone) and check the before/after.

### Limits (please read)

- It is a **simplified simulator**: it shows the main functions, not all of them, and does not reproduce the full interface or behavior of the real services.
- No action touches a real environment; everything happens in your browser.
- Messages, codes and flows are based on Microsoft's public documentation but **may change**; confirm in the official documentation before quoting or acting in production.
- The log paths mentioned in the script wizards should be verified on a real device.
- The server CPU usage is a **simplified model** for the exercise. KQL is a subset (where, project, extend, summarize, top, take, sort, count, distinct). The real `DeviceFileEvents` table does not record file reads; the simulator uses creation and modification as the load measure.
- **An exclusion lowers protection.** Use it only to fix a specific problem, with the smallest possible scope.

### Disclaimer

Independent educational project. **Not a Microsoft product**, and not affiliated with, sponsored or endorsed by Microsoft. Microsoft, Intune, Windows, Entra, Azure and Defender are trademarks of their respective owners and are used only to identify the features the simulator demonstrates. All devices, users, demo KBs and numbers are fictitious. The real KBs on the "Windows updates" screen are a reference taken from Microsoft's public documentation; confirm on the official site before quoting.

### License

MIT. See [LICENSE](LICENSE).

### Author

Developed by **KaLeK** (William Santos).
