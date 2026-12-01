# Radar Digital

Inteligência comercial para agências de marketing. O Radar Digital encontra empresas de uma cidade, audita a presença digital de cada uma e responde **quais serviços ela precisa, quanto precisa e por quê**.

## O que faz
- **Descoberta de empresas** por segmento, nome ou endereço via OpenStreetMap (sem chave) ou Google Places, com deduplicação e processamento em lote.
- **Auditoria de presença digital:** encontra o site, verifica se funciona, HTTPS, celular, SEO, tecnologia datada, identidade visual, vídeos, conteúdo e redes sociais.
- **Motor de necessidades de serviço:** nota de 0 a 100 para Website, Design, Vídeo, Conteúdo e Redes sociais, cada uma com evidências, pontos fortes, nível de confiança e serviços recomendados (ex.: "Vídeos curtos (Reels/TikTok)", "Identidade visual e logo").
- **Pesos por segmento:** vídeo pesa mais para restaurante do que para contabilidade.
- **Sem dados inventados:** o que não foi verificado só reduz a confiança e nunca vira problema.
- **Diagnóstico com IA (Claude)** que transforma as evidências em argumentos de venda.
- **Dashboard, ranking por serviço, mapa, CRM e relatórios.**

## Stack
Next.js 15 (App Router) · React 19 · TypeScript · Tailwind v4 · Supabase (Postgres + RLS multi-tenant) · Anthropic API · Trigger.dev · Zod · Vitest
