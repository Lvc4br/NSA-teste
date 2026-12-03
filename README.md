# NSA 2.0 — Protótipo de portal acadêmico

Front-end demonstrativo do **NSA 2.0**, desenvolvido com React e Vite. Este repositório é uma base experimental de interface para o TCC da equipe, cujo tema de trabalho é **“Ecossistema Digital de Gestão, Inovação e Conexão Educacional: NSA 2.0 e Portal CPS”**.

O TCC propõe dois produtos complementares: NSA 2.0 (plataforma autenticada de gestão e acompanhamento escolar) e Portal CPS (portal público de descoberta, projetos, portfólios, eventos e oportunidades). Este repositório cobre apenas o protótipo inicial do NSA; não contém o ecossistema completo nem o Portal CPS.

Documentação conceitual e proposta acadêmica: [Lab-Tecnico-Etec/lab-central — Ecossistema NSA 2.0 + Portal CPS](https://github.com/Lab-Tecnico-Etec/lab-central/tree/docs/ecossistema-nsa-portal-cps/projetos/ecossistema-cps) e [proposta do TCC](https://github.com/Lab-Tecnico-Etec/lab-central/blob/docs/ecossistema-nsa-portal-cps/projetos/tcc-etec/README.md).

**Status acadêmico:** tema escolhido pela equipe como proposta; aprovação formal, orientação, cronograma e escopo final dependem da ETEC.

## Arquitetura de referência do TCC

Os diagramas consolidados, modelo lógico de dados, fluxos, matriz de permissões, deployment, contratos de API, ADRs e plano de testes estão na [documentação de arquitetura do TCC](https://github.com/Lab-Tecnico-Etec/lab-central/tree/main/projetos/tcc-etec/arquitetura).

A arquitetura descrita é uma **proposta-alvo**. Este repositório ainda não contém backend FastAPI, banco PostgreSQL ou autenticação real. O código atual continua sendo um protótipo React/Vite com dados simulados.

## Estado real

- **Implementado:** telas de demonstração, navegação SPA, layout compartilhado e alternância de perfis simulados.
- **Dados:** objetos locais em `src/services/mock/mockData.js`.
- **Sessão:** estado local com `sessionStorage`; não comprova a identidade de ninguém.
- **Não implementado:** autenticação real, backend acadêmico, banco de dados, integração oficial, persistência de notas/frequência, autorização de servidor ou gestão real de usuários.
- **Qualidade:** scripts de desenvolvimento, build, preview e testes Node nativos. Os testes validam a consistência dos dados simulados e mantêm explícitos os limites de segurança do login demonstrativo; ainda não cobrem fluxos de interface em navegador.

## Arquitetura

A descrição do estado atual deste repositório e do caminho de evolução está em [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md). A arquitetura completa do ecossistema e os diagramas transversais estão na [central do TCC](https://github.com/Lab-Tecnico-Etec/lab-central/tree/main/projetos/tcc-etec/arquitetura).


```mermaid
flowchart TD
    A[index.html] --> B[main.jsx]
    B --> C[BrowserRouter + AuthContext demo]
    C --> D[AppRoutes]
    D --> E[Pages and shared components]
    C --> F[Mock data]
    C <--> G[sessionStorage]
    H[Real API / database] -. not implemented .-> D
```

### Modelo de domínio acadêmico (conceitual)

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : has
    CLASS ||--o{ ENROLLMENT : groups
    SUBJECT ||--o{ CLASS_SUBJECT : includes
    CLASS ||--o{ CLASS_SUBJECT : offers
    STUDENT ||--o{ GRADE : receives
    SUBJECT ||--o{ GRADE : belongs_to
    STUDENT ||--o{ ATTENDANCE_RECORD : has
    CLASS_SUBJECT ||--o{ ATTENDANCE_RECORD : records
    CLASS_SUBJECT ||--o{ SCHEDULE_SLOT : scheduled_as
    STUDENT ||--o{ REQUEST : submits
    STUDENT ||--o{ NOTIFICATION : receives
```

Este é um **modelo de referência para evolução**, não um esquema de banco implementado. Hoje, notas, frequência, disciplinas, horários e perfil são objetos estáticos em `mockData.js`; as entidades não têm IDs persistidos, relacionamentos de banco, histórico de alterações nem trilha de auditoria. Antes de conectar dados reais, definir chaves, autorização por papel, histórico auditável de mudanças em notas/frequência e política de acesso a documentos/solicitações. O protótipo não deve receber dados reais de alunos.

```text
index.html
  └─ src/main.jsx
      ├─ BrowserRouter
      ├─ AuthProvider (estado demonstrativo)
      └─ src/App.jsx
          └─ src/routes/AppRoutes.jsx
              ├─ /login → Login
              └─ rotas protegidas → páginas
                  ├─ Dashboard
                  ├─ Grades / Attendance
                  ├─ Schedule / Subjects
                  ├─ Documents / Requests
                  ├─ Notifications / Profile
                  └─ AppLayout e componentes comuns
```

### Camadas e responsabilidades

- `src/main.jsx`: ponto de entrada React, roteador, contexto de sessão e estilos globais.
- `src/App.jsx`: composição da aplicação.
- `src/routes/AppRoutes.jsx`: definição das rotas e guarda visual `RequireAuth`.
- `src/context/AuthContext.jsx`: escolhe perfil de aluno ou professor a partir de dados locais e registra a escolha no `sessionStorage`.
- `src/pages/`: telas por área funcional.
- `src/components/`: layout e componentes visuais reutilizáveis.
- `src/services/mock/mockData.js`: dados de demonstração.
- `src/services/api/`: módulos preparados para chamadas de API; sua presença não significa que exista backend conectado.
- `src/styles/`: estilos globais e responsivos.

A proteção de rotas é somente lógica de interface. Qualquer usuário pode escolher um perfil demonstrativo; não use dados reais ou credenciais reais.

## Rotas documentadas

| Caminho | Tela |
|---|---|
| `/login` | seleção de perfil demonstrativo |
| `/` | painel |
| `/notas` | notas demonstrativas |
| `/frequencia` | frequência demonstrativa |
| `/horario` | horário |
| `/disciplinas` | disciplinas |
| `/notificacoes` | aviso/estado da funcionalidade |
| `/documentos` | documentos demonstrativos |
| `/solicitacoes` | solicitações demonstrativas |
| `/perfil` | perfil e saída da sessão |

Confira `src/routes/AppRoutes.jsx` antes de adicionar ou renomear rotas. O guia [README-NAVEGACAO.md](./README-NAVEGACAO.md) explica os caminhos de arquivo com mais detalhe.

## Requisitos e comandos

- Node.js e npm.

```bash
npm install
npm run dev
npm run build
npm run preview
```

O build usa o caminho-base `/NSA-2.0/`; `vite.config.js` e o roteamento precisam permanecer alinhados caso o local de publicação mude.

## Verificação automatizada

O workflow `.github/workflows/ci.yml` executa `npm ci`, `npm run build` e `npm test` em pushes e pull requests. Os testes são de dados/limites do protótipo, não testes end-to-end; acessibilidade, fluxos de navegação em navegador e revisão de segurança continuam como trabalho futuro.

## Segurança, implantação e limitações

- Não inserir dados pessoais ou escolares reais: o projeto não tem controles de acesso reais.
- Não armazenar segredos no front-end.
- Build concluído é apenas uma verificação de compilação, não valida segurança ou correção funcional.
- Não há pipeline de testes automatizados/lint definido nos scripts atuais.
- A publicação de arquivos estáticos não transforma o protótipo em sistema conectado; links e rotas precisam ser servidos com fallback de SPA.
- A documentação de build e auditoria de dependências descreve verificações pontuais e não garante ausência de vulnerabilidades futuras.

**Autor:** Luca Toniolo — [@Lvc4br](https://github.com/Lvc4br)
