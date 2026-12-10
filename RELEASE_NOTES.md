# Endpoint Lab v2.4.0

## English

**Study and demo simulator for endpoint administrators.** Endpoint Lab exists because building a real Intune, Entra ID and Azure environment is complex and costly. It reproduces the main administrator tasks in a single offline HTML file, with fictitious data, so students and professionals can practice without deploying anything. It shows the essentials, not the whole product.

What is new since v1.9.1:
- **Two more portals** with a switcher: Microsoft Entra ID and a basic Azure (resource groups, VMs, estimated cost). Light, gray "portal" theme.
- **Entra users**: reset password, revoke sessions, require MFA re-registration, block sign-in, MFA devices and methods, full reset, before/after history, assigned licenses, sign-in and audit logs with real error codes.
- **Conditional Access** with a What If tool tied to the simulated sign-in (device compliance from Intune is considered), **admin roles**, **app registrations** and enterprise applications.
- **Intune device actions** (single and bulk) with history, and **step-by-step wizards** for platform scripts and remediations with templates and a script checker.
- **Linked portals**: global search, connected-context card on user and device pages.
- **Executive reports** with a new header; no global bar when printing.
- Layout fixes: modals now open above the header; narrow-screen text wrapping.

Notes:
- Not a Microsoft product; no affiliation. Messages, codes and flows follow public Microsoft documentation and may change; confirm before acting in production. Log paths in the script wizards should be verified on a real device.
- On a new Windows PC, the browser may show a security warning (SmartScreen) for a downloaded HTML file. It is a single local file with no installer. Choose "Keep" in the download bar, then open it with Chrome or Edge, or use the GitHub Pages site.
- SHA-256 of index.html: 1fbe11c2e313c6763d62b87df6b3c3e5b19cd1ff84df68ab61725a2f807069d1

## Português

**Simulador de estudo e demonstração para administradores de endpoints.** O Endpoint Lab existe porque montar um ambiente real de Intune, Entra ID e Azure é complexo e custa caro. Ele reproduz as principais tarefas do administrador em um único arquivo HTML offline, com dados fictícios, para estudantes e profissionais praticarem sem subir nada. Mostra o essencial, não o produto inteiro.

Novidades desde a v1.9.1:
- **Mais dois portais** com seletor: Microsoft Entra ID e um Azure básico (grupos de recursos, VMs, custo estimado). Tema "portal" cinza claro.
- **Usuários do Entra**: redefinir senha, revogar sessões, exigir novo registro de MFA, bloquear login, aparelhos e métodos de MFA, redefinição completa, histórico antes/depois, licenças atribuídas, logs de entrada e auditoria com códigos de erro reais.
- **Acesso condicional** com ferramenta What If ligada ao login simulado (considera a conformidade do dispositivo no Intune), **funções de administrador**, **registros de aplicativo** e aplicativos empresariais.
- **Ações de dispositivo no Intune** (individuais e em massa) com histórico, e **assistentes passo a passo** para scripts de plataforma e remediações, com modelos e verificador de script.
- **Portais interligados**: pesquisa global e cartão de contexto conectado nas páginas de usuário e dispositivo.
- **Relatórios executivos** com cabeçalho novo; sem a barra global ao imprimir.
- Correções de layout: janelas abrem acima do cabeçalho; quebra de texto em telas estreitas.

Observações:
- Não é produto Microsoft; sem afiliação. Mensagens, códigos e fluxos seguem a documentação pública da Microsoft e podem mudar; confirme antes de agir em produção. Os caminhos de log dos assistentes de script devem ser conferidos em um dispositivo real.
- Em um Windows novo, o navegador pode mostrar um aviso de segurança (SmartScreen) para um HTML baixado. É um único arquivo local, sem instalador. Escolha "Manter" na barra de downloads e abra no Chrome ou no Edge, ou use o site do GitHub Pages.
- SHA-256 do index.html: 1fbe11c2e313c6763d62b87df6b3c3e5b19cd1ff84df68ab61725a2f807069d1

---

# Endpoint Lab v1.9.1

## English

**First public release.** A single-file Intune-style endpoint management simulator for demos, training and corporate presentations. All data is fictitious; nothing leaves your browser.

Highlights:
- Intune-style console with a left vertical menu, always-light UI, Portuguese and English.
- Devices by platform, compliance, configuration, scripts, remediations, update rings and monthly KBs.
- **Windows updates** screen: B / D / OOB explained, quality vs feature updates, Windows 11 24H2 / 25H2 / 26H2 support table, real KBs per month (June to November 2026) with dates.
- Windows Autopilot and enrollment flow.
- **Executive reports** for Windows and Linux, built from the live demo state, exported as PDF (print) and CSV.
- Favorites in the menu, blue (Microsoft) and red themes.

Notes:
- Not a Microsoft product; no affiliation. Real KB data was checked against Microsoft Learn on 2026-12-07; confirm before quoting.
- On a new Windows PC, the browser may show a security warning for a downloaded HTML file. It is a single local file with no installer. Open it with Chrome or Edge, or use the GitHub Pages site.
- SHA-256 of index.html: 3aa0dfa5c24e680c19ae56786a2d2035d68e3f417ee464ab2926297d4ae64968

## Português

**Primeira versão pública.** Simulador de gestão de endpoints no estilo Intune, em um único arquivo, para demonstrações, treinamento e apresentações corporativas. Todos os dados são fictícios; nada sai do seu navegador.

Destaques:
- Console no estilo Intune com menu lateral vertical, interface sempre clara, português e inglês.
- Dispositivos por plataforma, conformidade, configuração, scripts, remediações, anéis de atualização e KBs mensais.
- Tela **Atualizações do Windows**: B / D / OOB explicados, qualidade x recurso, tabela de suporte do Windows 11 24H2 / 25H2 / 26H2, KBs reais por mês (junho a novembro de 2026) com datas.
- Fluxo de registro e Windows Autopilot.
- **Relatórios executivos** de Windows e Linux, gerados a partir do estado da demonstração, em PDF (imprimir) e CSV.
- Favoritos no menu, tema azul (Microsoft) e tema vermelho.

Observações:
- Não é produto Microsoft; sem afiliação. Os KBs reais foram conferidos na Microsoft Learn em 07/12/2026; confirme antes de citar.
- Em um Windows novo, o navegador pode mostrar um aviso de segurança para um HTML baixado. É um único arquivo local, sem instalador. Abra no Chrome ou no Edge, ou use o site do GitHub Pages.
- SHA-256 do index.html: 3aa0dfa5c24e680c19ae56786a2d2035d68e3f417ee464ab2926297d4ae64968
