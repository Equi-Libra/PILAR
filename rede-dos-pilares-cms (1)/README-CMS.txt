
# Rede dos Pilares — CMS integrado (Decap CMS)

Edite `pilares.json` e os arquivos em `obras/` **direto pelo site** via `/admin/`.
Requer Netlify **Identity** + **Git Gateway** (grátis).

## Como ativar (passo a passo)
1. Migrar do Netlify Drop para **repositório**:
   - Suba esta pasta em um repositório GitHub.
   - Na Netlify, crie um novo site a partir do repositório (Build: estático).
2. **Habilitar Identity**:
   - Netlify → seu site → **Identity** → **Enable Identity**.
   - Em Settings de Identity: **Registration: Invite only** (apenas você).
3. **Habilitar Git Gateway**:
   - Identity → **Services** → **Enable Git Gateway**.
4. **Convidar seu e-mail**:
   - Identity → **Invite users** → envie para o seu e-mail.
   - Abra o link, defina senha e faça login.
5. **Acessar o CMS**:
   - Vá para `https://SEU_SITE.netlify.app/admin/`.
   - Faça login (Netlify Identity).

## Como usar
- **Pilares (lista pública)**: edite `pilares.json` pela seção "Pilares (lista pública)".
- **Obras**: crie/edite arquivos JSON individuais dentro de `obras/`.
  - Cada painel aceita: `bg`, `caption`, `audio` (opcional).
  - Envie imagens e sons para a pasta **/media** pelo próprio CMS.

## Leitura
- Usuário final acessa `index.html` → clica em **Ler**.
- O leitor (`ler.html`) renderiza `obras/<slug>.json`.
- Se houver `audio` em um painel, aparece um botão 🔊 para tocar (com clique do usuário).
