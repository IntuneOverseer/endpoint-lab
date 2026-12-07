# Endpoint Lab

**PT-BR** · [English below](#english)

Simulador de gestão de endpoints no estilo do Microsoft Intune, em **um único arquivo HTML**. Roda direto no navegador, sem instalação, sem servidor e sem conta. Todos os dados são **fictícios** e ficam salvos só no seu navegador.

## Para que serve

- **Apresentar as principais funcionalidades do Intune** de forma visual e prática, sem depender de um tenant real.
- **Treinamento**: ensinar grupos, implantação de aplicativos, anéis de atualização, KBs mensais, registro de dispositivos (Autopilot) e relatórios, sem risco para o ambiente de produção.
- **Apresentação em ambiente corporativo**: demonstrar o fluxo de ponta a ponta (grupo, deploy, anel, relatório executivo) em reuniões, workshops e compartilhamento de tela.
- **Portfólio e entrevistas**: mostrar o raciocínio de administração de endpoints funcionando, em cerca de 10 minutos.

## Como usar

1. Abra o site: https://intuneoverseer.github.io/endpoint-lab/
2. Ou baixe o `index.html` (ou o arquivo da página de Releases) e abra no Chrome ou Edge. Funciona offline.
3. O botão **Restaurar demonstração**, no rodapé do menu lateral, volta tudo ao estado inicial.

## Principais áreas

| Área | O que mostra |
| --- | --- |
| Dispositivos | Lista por plataforma (Windows, iOS/iPadOS, macOS, Android, Linux), conformidade, configuração, scripts e remediações |
| Atualizações do Windows | Atualizações de qualidade (B, D e OOB), diferença entre qualidade e recurso, versões 24H2, 25H2 e 26H2, KBs reais por mês, anéis de atualização |
| KBs mensais | KBs fictícios para listar dispositivos, validar, liberar por anel e gerar relatório |
| Registro (Enrollment) | Windows Autopilot e restrições de registro |
| Aplicativos e Grupos | Implantação, grupos estáticos e dinâmicos |
| Segurança (Defender) | Vulnerabilidades, exposição e recomendações |
| Relatórios | Distribuição de atualizações e **relatórios executivos de Windows e Linux** (PDF e CSV, gerados a partir do estado da demonstração) |
| Extras | Favoritos no menu, português e inglês, tema azul (Microsoft) e tema vermelho, tema sempre claro |

## Roteiro de demonstração (cerca de 10 minutos)

1. Criar um **grupo** de dispositivos.
2. Fazer um **deploy** para esse grupo.
3. Criar o **anel de atualização** que vai receber as atualizações.
4. Em **KBs mensais**, validar e liberar o KB de demonstração por anel.
5. Gerar o **relatório executivo** em PDF (botão Imprimir / Salvar PDF).

## Aviso

Projeto independente e educacional. **Não é um produto Microsoft** e não tem afiliação, patrocínio ou endosso da Microsoft. Microsoft, Intune, Windows, Entra e Defender são marcas de seus respectivos proprietários e aparecem apenas para identificar as funções que o simulador demonstra. Todos os dispositivos, usuários, KBs de demonstração e números são fictícios. Os KBs reais da tela "Atualizações do Windows" servem de referência e vêm da documentação pública da Microsoft; confirme no site oficial antes de citar.

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).

## Autor

Desenvolvido por **KaLeK** (William Santos).

---

## English

Endpoint management simulator in the style of Microsoft Intune, in **a single HTML file**. It runs straight in the browser: no install, no server, no account. All data is **fictitious** and stays only in your browser.

### What it is for

- **Presenting the main Intune features** visually and hands-on, without needing a real tenant.
- **Training**: teach groups, app deployment, update rings, monthly KBs, device enrollment (Autopilot) and reports, with no risk to production.
- **Corporate presentations**: demo the end-to-end flow (group, deploy, ring, executive report) in meetings, workshops and screen shares.
- **Portfolio and interviews**: show endpoint administration reasoning working, in about 10 minutes.

### How to use

1. Open the site: https://intuneoverseer.github.io/endpoint-lab/
2. Or download `index.html` (or the file from the Releases page) and open it in Chrome or Edge. It works offline.
3. **Restore demo** (sidebar footer) resets everything to the initial state.

### Main areas

- **Devices**: lists by platform, compliance, configuration, scripts and remediations.
- **Windows updates**: quality updates (B, D, OOB), quality vs feature, 24H2/25H2/26H2, real KBs per month, update rings.
- **Monthly KBs**: fictitious KBs to list devices, validate, release by ring and report.
- **Enrollment**: Windows Autopilot and enrollment restrictions.
- **Apps and Groups**: deployment, static and dynamic groups.
- **Security (Defender)**: vulnerabilities, exposure and recommendations.
- **Reports**: update distribution and **Windows and Linux executive reports** (PDF and CSV, built from the live demo state).
- **Extras**: favorites in the menu, Portuguese and English, blue (Microsoft) and red themes, always-light UI.

### Demo script (about 10 minutes)

1. Create a device **group**.
2. Run a **deploy** to that group.
3. Create the **update ring** that will receive updates.
4. In **Monthly KBs**, validate and release the demo KB by ring.
5. Generate the **executive report** as PDF (Print / Save PDF button).

### Disclaimer

Independent educational project. **Not a Microsoft product**, and not affiliated with, sponsored or endorsed by Microsoft. Microsoft, Intune, Windows, Entra and Defender are trademarks of their respective owners and are used only to identify the features the simulator demonstrates. All devices, users, demo KBs and numbers are fictitious. The real KBs on the "Windows updates" screen are a reference taken from Microsoft's public documentation; confirm on the official site before quoting.

### License

MIT. See [LICENSE](LICENSE).

### Author

Developed by **KaLeK** (William Santos).
