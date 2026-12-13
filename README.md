# Calculadora de Migração — build sem badge

Cópia estática do app publicado em `https://calculomigraao.lovable.app/`, com o
widget/edit-badge da Lovable removido do HTML. O app em si (cálculo, layout,
logo, CTA do WhatsApp) está intacto: os assets são byte a byte os mesmos do site.

**Publicado em:** https://abrisque18-cmd.github.io/

## O que foi removido
- `<style>` inline que vestia o badge (`#lovable-badge`, `#lovable-badge-cta`, ...)
- `<aside id="lovable-badge">` com "Edit with ❤️ Lovable"
- script que tratava o botão de fechar do badge
- `<script defer src="/__l5e/events...js">` (analytics da Lovable, só existe no domínio deles)

## Hospedagem
GitHub Pages, repo `abrisque18-cmd/abrisque18-cmd.github.io` (branch `main`, raiz).
O site precisa ser servido na raiz do domínio porque o router do app (TanStack
Start) usa caminhos absolutos (`/assets/...`) e basepath `/`. Por isso o repositório
é o user site do GitHub Pages, e não um project site em subpasta.

Deploy = `git push` na `main`. Qualquer outro host que sirva na raiz funciona
(Vercel, Netlify, Cloudflare Pages, Nginx) sem mudar nada.

## Rodar local
```powershell
node "C:\Users\Arnaldo\AppData\Local\Temp\opencode\serve-static.mjs" "C:\Users\Arnaldo\Documents\Projeto Padrão\calculadora-migracao-clean" 4173
# http://localhost:4173
```

## Se você tiver acesso ao projeto na Lovable
O badge é injetado pelo host deles quando `hide_badge = false` (workspace Free).
Duas formas de matar no domínio `.lovable.app`:

1. Plano pago → Publicar → opção de esconder o badge.
2. Sem upgrade, override de CSS no projeto (`src/index.css`):
```css
#lovable-badge { display: none !important; }
```

## Estrutura
```
index.html          # HTML do app, já sem o badge
favicon.png
assets/             # JS/CSS/imagens do build original
manifest.txt        # lista dos arquivos baixados
```
