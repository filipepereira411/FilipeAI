# FilipeAI

Central de Acesso do FilipeAI (portal de Cliente e de Administração) em **HTML + CSS + JS puro**,
num único `index.html` com routing por *hash*.

- Produção: https://filipeai-liart.vercel.app (domínio do projeto `filipeai` na Vercel)
- Repositório: https://github.com/filipepereira411/FilipeAI
- Fonte original: versão "fixed" gerada no Arena — https://01a25a6a-ee38-7461-94de-2cb8834c528e.arena.site

## Funcionalidades

- Entrar, registar e recuperar palavra-passe, em duas áreas separadas (Cliente e Administrador).
- Chat com a IA de demonstração e histórico de conversas por utilizador.
- Painel de administração: lista de utilizadores, bloquear/desbloquear e ver registos.
- Sessão persistida em `localStorage`; sem backend.

## Rotas

| Rota | O que é |
| --- | --- |
| `#/` | Escolha de área (Cliente / Administrador). |
| `#/cliente/login` · `#/cliente/registo` · `#/cliente/recuperar` | Acesso do cliente. |
| `#/cliente/chat` | Chat do cliente (requer sessão). |
| `#/admin/login` · `#/admin/registo` · `#/admin/recuperar` | Acesso do administrador. |
| `#/admin/painel` | Painel de gestão (requer sessão de administrador). |

O antigo ecrã falso de erro (`#/recuperacao`, "Algo deu errado") foi **removido**, com todos os
pontos de entrada e links que lhe apontavam. Qualquer rota desconhecida cai no ecrã inicial.

## Contas de demonstração

| Perfil | E-mail | Palavra-passe |
| --- | --- | --- |
| Cliente | `cliente@filipe.ai` | `Cliente@1234` |
| Administrador | `admin@filipe.ai` | `Admin@1234` |

Os utilizadores, as palavras-passe (com hash local), as conversas e os registos são simulados
em `localStorage`. Limpar os dados do site repõe as contas de demonstração.

## Ficheiros

| Ficheiro | Descrição |
| --- | --- |
| `index.html` | Aplicação completa (markup, estilos e um único bloco de JavaScript). |
| `README.md` | Este documento. |
| `LEIA-ME.md` | Guia rápido em português. |

O único conteúdo externo é o Tailwind (CDN browser) e as fontes do Google.

## Deploy

Publicado na Vercel (scope `flda-2`) no projeto `filipeai`, ligado a este repositório com
produção na branch `main`: **cada push para `main` gera um deploy automático**. Deploy manual,
se necessário:

```powershell
cd "C:\Users\JCPereira\Desktop\Filipe Pereira\sites\FilipeAI"
vercel deploy --prod --yes --scope flda-2
```

## Histórico

- Site de erros: https://01a25a2d-df57-724a-a26d-f02967d87141.arena.site/
- FilipeAI (error version): https://01a25a4e-dc3c-7503-9128-8e292f2ef5d5.arena.site/
- FilipeAI (fixed): https://01a25a6a-ee38-7461-94de-2cb8834c528e.arena.site/
- Arena AI: https://arena.ai/c/01a25a2d-df1e-7af5-a9ce-50221f2fba63
- 2026-12-09: ecrã falso de erro (`#/recuperacao`) removido do projeto publicado.
