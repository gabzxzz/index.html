# Programa 45 Dias de Transformação — Landing Page

## Estrutura
```
/
├── landing-45dias.html   # Página principal (único arquivo)
├── vercel.json           # Configuração de deploy e headers
└── .gitignore
```

## Deploy no Vercel

### Opção 1 — Interface Web (mais simples)
1. Acesse [vercel.com](https://vercel.com) e faça login
2. Clique em "Add New Project"
3. Faça upload desta pasta ou conecte ao GitHub
4. Vercel detecta automaticamente o tipo de projeto
5. Clique em "Deploy"

### Opção 2 — CLI
```bash
npm i -g vercel
vercel --prod
```

### Opção 3 — GitHub
1. Suba os arquivos para um repositório GitHub
2. Conecte o repositório no Vercel
3. Deploy automático a cada push na branch main

## Checkout
- Link Kiwify: https://pay.kiwify.com.br/xIsE6BA
- 6 botões de compra conectados ao checkout
- 1 sticky CTA mobile

## Checklist pré-publicação
- [ ] Substituir número WhatsApp (atualmente placeholder)
- [ ] Adicionar links reais de Termos de Uso e Política de Privacidade
- [ ] Instalar Meta Pixel (Facebook/Instagram Ads)
- [ ] Instalar Google Analytics / Tag Manager
- [ ] Testar checkout Kiwify em mobile e desktop
- [ ] Adicionar domínio personalizado no Vercel
- [ ] Atualizar og:url e link canonical com o domínio final

## Performance
- HTML único auto-contido (~92KB gzipped ~28KB)
- 0 JavaScript externo
- Fonts Google carregadas de forma não-bloqueante
- SVG avatares inline (sem requests externos)
- Scroll animations com IntersectionObserver (passive)
