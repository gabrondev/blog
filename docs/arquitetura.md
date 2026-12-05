# Arquitetura-alvo

Descrevo aqui a arquitetura prevista para o blog e o CMS. O projeto ainda está em concepção; os componentes descritos não estão implementados.

## Limites e responsabilidades

Planejo duas aplicações frontend distintas, o blog público e o CMS, com React, Next.js, TypeScript e Tailwind CSS. Ambas se comunicarão com um backend compartilhado em NestJS. Um core reunirá o domínio compartilhado. Organizo esses limites conceitualmente como `frontend`, `cms`, `backend` e `core`; os caminhos físicos ainda serão definidos.

Usarei PostgreSQL no Supabase como fonte de verdade dos artigos, acessado pelo Prisma. O corpo Markdown ficará integralmente em uma coluna TEXT; metadados, tags, estado editorial e referências de mídia serão relacionais. Armazenarei os objetos no Cloudflare R2 e seus metadados e relações no banco. O código e a documentação ficarão no GitHub.

## Conteúdo, apresentação e publicação

Usarei Markdown com GFM para escrever os artigos. A exportação pública incluirá título, autor, descrição, datas, tags, URL canônica, corpo integral e referências absolutas aos assets. Índices de pesquisa e arquivos exportados serão derivados do conteúdo armazenado no banco. Planejo compartilhar as regras de renderização entre o blog e o preview do CMS, incluindo tratamento seguro do conteúdo e realce de código preferencialmente no servidor.

No blog, pretendo usar Server Components e geração estática ou incremental conforme a necessidade, com interatividade no navegador quando apropriada. O CMS será interativo. Publicarei conteúdo sem novo deploy, por meio de revalidação autenticada das páginas e recursos afetados. A persistência no banco e a disponibilidade pública serão verificadas como etapas distintas.

## Segurança e operação

Planejo autorizar operações administrativas no backend e restringir o acesso a rascunhos e mídia privada. A arquitetura deverá contemplar validação de dados e uploads, proteção de sessões e prevenção de XSS, CSRF, SSRF e abuso de endpoints. Vercel e Fly.io são os destinos previstos para os frontends e o backend. Incluirei backup, restauração e rollback no planejamento de operação.
