# LEIA-ME — FilipeAI

Guia rápido. A documentação completa está no [README.md](README.md).

## O que é

Central de Acesso do **FilipeAI**: portal de Cliente (chat com a IA) e de Administração
(gestão de utilizadores), feito num único `index.html` com HTML/CSS/JS puro.

## Abrir

- Produção: https://filipeai-liart.vercel.app
- Código: https://github.com/filipepereira411/FilipeAI

## Entrar (contas de demonstração)

| Perfil | E-mail | Palavra-passe |
| --- | --- | --- |
| Cliente | `cliente@filipe.ai` | `Cliente@1234` |
| Administrador | `admin@filipe.ai` | `Admin@1234` |

Também pode criar conta em `#/cliente/registo` ou `#/admin/registo`. Tudo fica guardado no
`localStorage` do browser — não há servidor nem base de dados. Limpar os dados do site repõe
as contas de demonstração.

## Onde ir

| Rota | O quê |
| --- | --- |
| `#/` | Escolher Cliente ou Administrador |
| `#/cliente/login` · `#/cliente/chat` | Acesso e chat do cliente |
| `#/admin/login` · `#/admin/painel` | Acesso e painel do administrador |
| `#/cliente/recuperar` · `#/admin/recuperar` | Recuperar palavra-passe |

O antigo ecrã de erro (`#/recuperacao`) já não existe.

## Local

```powershell
cd "C:\Users\JCPereira\Desktop\Filipe Pereira\sites\FilipeAI"
npx serve .
```

## Publicar

```powershell
git push   # deploy automático na Vercel (projeto filipeai, produção em main)
```

Deploy manual: `vercel deploy --prod --yes --scope flda-2` dentro da pasta do projeto.
