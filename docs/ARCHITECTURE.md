# NSA 2.0 — arquitetura do repositório

> Este documento descreve o estado real do código neste repositório e aponta para a arquitetura-alvo do TCC. Não confundir protótipo de interface com sistema acadêmico operacional.

## Estado atual observado

- React 18 + JavaScript + Vite.
- Navegação com React Router.
- Contexto de autenticação demonstrativo em `src/context/AuthContext.jsx`.
- Dados locais em `src/services/mock/mockData.js`.
- Estado de sessão de demonstração em `sessionStorage`.
- Telas de dashboard, notas, frequência, horários, disciplinas, documentos, solicitações, notificações e perfil.
- Scripts atuais: `dev`, `build`, `test`, `preview`.
- Testes Node nativos para dados e salvaguardas do protótipo.

## Diagrama do código existente

```mermaid
flowchart TD
  html[index.html] --> main[src/main.jsx]
  main --> router[React Router]
  router --> auth[AuthContext demonstrativo]
  auth --> routes[AppRoutes.jsx]
  routes --> pages[Páginas React]
  pages --> components[Componentes compartilhados]
  auth --> mock[mockData.js]
  auth <--> storage[sessionStorage]
  api[services/api/] -. sem backend conectado .-> routes
```

## Limites explícitos

| Capacidade | Situação |
|---|---|
| Interface React | Implementada como protótipo |
| Navegação SPA | Implementada |
| Perfis aluno/professor | Simulados |
| Dados acadêmicos | Mock local |
| Login real | Não implementado |
| API FastAPI | Não implementada/conectada |
| PostgreSQL | Não configurado |
| Autorização no servidor | Não existe |
| Auditoria acadêmica | Não existe |
| Integração CPS | Não existe |

## Arquitetura-alvo

A proposta de arquitetura C4, componentes, modelo de dados, sequências, RBAC, implantação, OpenAPI e testes está na [documentação central do TCC](https://github.com/Lab-Tecnico-Etec/lab-central/tree/main/projetos/tcc-etec/arquitetura).

## Próximas etapas técnicas

1. Confirmar escopo e critérios com orientador.
2. Definir backend FastAPI modular e banco PostgreSQL de desenvolvimento.
3. Definir migrations, modelos, schemas e contratos.
4. Implementar autenticação de teste e autorização por objeto/perfil no servidor.
5. Substituir mocks gradualmente por API, sem conectar dados reais.
6. Adicionar testes de UI e integração.
7. Rever base path do Vite e rotas conforme hospedagem pretendida.
8. Adicionar lint, auditoria de dependências e CI para testes relevantes.

## Comandos

```bash
npm ci
npm run dev
npm run build
npm test
npm run preview
```

Build verde não equivale a segurança, persistência ou prontidão institucional.
