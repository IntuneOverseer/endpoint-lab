# Endpoint Lab v2.9.0

## English

**New SharePoint Online portal (simulated), plus the Exchange Online portal from v2.8.0.** Pick "SharePoint Online" in the portal switcher (the "Sp" tile).
- **Sites:** team and communication sites. Create a site and pick the owner. Each site has Owners (full control), Members (edit) and Visitors (read), where you can add users or Entra security groups.
- **Sharing and links:** the site sharing level can never be more open than the organization level. Create links (Anyone, People in your organization, Specific people) with permission and expiry, and revoke them. Restricting a site breaks the links that depended on the old level.
- **Storage quota:** per-site maximum of 25 TB. Asking for 40 TB is refused; the quota can only be set when the tenant is in Manual mode (Automatic returns a generic error). Commands use megabytes (25 TB = 26,214,400 MB).
- **Access tester:** see whether a person has access to a site or can open a link, and why not (revoked, expired, policy, not on the list, not a guest yet).
- **Guided scenarios:** project site with permission groups; external partner link; the 40 TB quota. Organization settings, command history, audit and global search included.
- **Fixes:** the "Open delegation" button in the Exchange tester and the scenario "Open" buttons now navigate; reloading the page keeps you on the same screen.

Notes: not a Microsoft product; fictitious data; simplified model. SHA-256: fc6a090c2b3bd1a1ba97d78f1abd8ad858b85d14096d084b09a39ac0e29b7710

## Português

**Novo portal SharePoint Online (simulado), junto com o portal Exchange Online da v2.8.0.** Escolha "SharePoint Online" no seletor de portais (o ícone "Sp").
- **Sites:** de equipe e de comunicação. Crie um site e escolha o proprietário. Cada site tem Proprietários (controle total), Membros (edição) e Visitantes (leitura), onde dá para adicionar usuários ou grupos de segurança do Entra.
- **Compartilhamento e links:** o nível do site nunca pode ser mais aberto que o da organização. Crie links (Qualquer pessoa, Pessoas da organização, Pessoas específicas) com permissão e validade, e revogue. Restringir um site derruba os links que dependiam do nível antigo.
- **Cota de armazenamento:** máximo de 25 TB por site. Pedir 40 TB é recusado; a cota só pode ser definida com o tenant em modo Manual (Automático dá erro genérico). Os comandos usam megabytes (25 TB = 26.214.400 MB).
- **Testador de acesso:** veja se uma pessoa tem acesso a um site ou abre um link, e por que não (revogado, expirado, política, fora da lista, ainda não é convidado).
- **Cenários guiados:** site de projeto com grupos de permissão; link para parceiro externo; cota de 40 TB. Inclui configurações da organização, histórico de comandos, auditoria e pesquisa global.
- **Correções:** o botão "Abrir delegação desta caixa" do testador do Exchange e os botões "Abrir" dos cenários agora navegam; ao dar F5 a tela continua a mesma.

Notas: não é um produto Microsoft; dados fictícios; modelo simplificado. SHA-256: fc6a090c2b3bd1a1ba97d78f1abd8ad858b85d14096d084b09a39ac0e29b7710

SmartScreen: o navegador pode avisar sobre o .html baixado; é um arquivo local único, sem instalador. Escolha "Manter" e abra no Chrome ou Edge. / The browser may warn about the downloaded .html; it is a single local file. Choose "Keep" and open it in Chrome or Edge.
