# PRD — Política de Privacidade NetSol Cliente (Vercel)

## Problem Statement
Criar um projeto para publicar (deploy) uma página HTML de Política de Privacidade na plataforma Vercel.

## Escolhas do usuário
- Tipo: HTML estático simples
- Estilo: manter HTML sem estilos
- E-mail de contato: pablorafael.2009@gmail.com
- Renomear Index.html → index.html: sim

## Arquitetura
Site estático, sem backend, sem build.
```
/app/vercel-project/
├── index.html      # Página principal
├── vercel.json     # Configuração Vercel (cleanUrls)
└── README.md       # Instruções de deploy
```

## Implementado (Jul/2026)
- index.html criado a partir do artefato original com meta charset/viewport e title.
- E-mail de contato substituído por pablorafael.2009@gmail.com.
- vercel.json com cleanUrls habilitado.
- README com 3 opções de deploy na Vercel (web, CLI, GitHub).
- ZIP gerado em /app/vercel-project.zip para upload direto.

## Backlog / Próximos passos
- (Opcional) Adicionar CSS mínimo se o usuário quiser melhor legibilidade.
- (Opcional) Configurar domínio próprio na Vercel.
- (Opcional) Adicionar favicon.
