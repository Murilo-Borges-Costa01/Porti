# Portfólio — Murilo Borges Costa

Site estático (HTML/CSS/JS puro) com 3 páginas: `index.html` (Sobre mim), `Projetos.html` e `Certificados.html`.

## O que foi melhorado

### Design
- Identidade visual refinada em cima da paleta original (roxo `#7c3aed` → ciano `#22d3ee` sobre fundo `#050016`), com um tema "terminal de código" que combina com o perfil de dev: hero em formato de terminal, títulos de seção estilo comentário de código (`// sobre-mim`), fontes **Sora** (display), **Inter** (texto) e **JetBrains Mono** (detalhes técnicos).
- Cards de projeto e certificado com hover, sombras e cantos consistentes.
- Layout 100% responsivo (testado em mobile 390px e desktop 1400px).

### Conteúdo
- **Certificados**: a página antiga mostrava só 5 certificados (imagens). Havia **22 certificados em PDF** já no seu repositório (Adobe, CorelDRAW, Marketing Digital, Pacote Office, Desenvolvimento Web, Lógica de Programação etc.) que não apareciam em lugar nenhum do site — agora estão organizados em categorias com cards clicáveis.
- **Projetos**: cada vídeo ganhou título e tecnologias em badges, além da legenda original revisada.
- Corrigido um nome de arquivo corrompido (`logica de programa#U00e7#U00e3o.pdf` → `logica-de-programacao.pdf`).
- Pequenos ajustes de digitação ("Web Desing" → "Web Design").

### Navegação e UX
- Item de menu ativo agora é destacado corretamente em cada página (antes, "Sobre mim" aparecia sempre marcado como atual, mesmo em Projetos/Certificados).
- Certificados abrem em um **lightbox** (modal) em vez de nova aba — mais rápido, sem perder o contexto da página. Continuam também abríveis por link direto (bom para leitores de tela e cópias de link).
- Ícones do GitHub/LinkedIn agora são SVG inline (nítidos em qualquer tela, sem requisição extra).

### Acessibilidade
- Link "pular para o conteúdo", `aria-current="page"` correto por página, `aria-label` em botões/links sem texto visível, foco visível (`:focus-visible`), `alt` descritivo em fotos e certificados, `prefers-reduced-motion` respeitado.

### Performance & SEO
- Removida a dependência do Bootstrap (usada só para 2-3 classes) — menos requisições, CSS 100% autoral.
- `loading="lazy"` nas imagens de ferramentas/ícones.
- Meta description, Open Graph e Twitter Card em todas as páginas.
- `robots.txt` e `sitemap.xml` adicionados (**atualize o domínio em `sitemap.xml`** antes de publicar).
- Headers de cache/segurança adicionados no `netlify.toml` (`X-Frame-Options`, `Cache-Control` para imagens/vídeos/PDFs, etc.).

### Limpeza de código
- Removidos arquivos mortos/duplicados: `css copy.css` (rascunho antigo não usado) e `Sobre mim.html` (idêntico ao `index.html`; o `netlify.toml` já redireciona essa URL para `/index.html`).
- CSS reorganizado com variáveis (`:root`), comentado por seção.

## Sobre os vídeos
Os arquivos em `video/*.mp4` são ponteiros do **Git LFS** (poucos bytes cada) — o conteúdo real dos vídeos fica armazenado à parte e só é baixado quando você faz `git lfs pull` no seu ambiente com o repositório completo. Por isso, ao testar os arquivos aqui, os vídeos aparecem vazios; isso é esperado e não é um problema introduzido pela atualização. Ao publicar (Netlify/GitHub com LFS habilitado) eles devem tocar normalmente, como antes.

## Pendências para você revisar
1. Atualizar `SEU-DOMINIO` em `sitemap.xml` com o domínio real do site.
2. Confirmar se a Netlify do seu projeto está configurada para Git LFS (necessário para os vídeos funcionarem em produção).
3. Se quiser, posso gerar um favicon dedicado (o atual reaproveita um logo de "Nail Designer" que não tem relação com o portfólio).
