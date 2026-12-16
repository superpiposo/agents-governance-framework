# Estrutura de Agentes e Governança do Projeto

> [!CAUTION]
> **REGRA SUPREMA (DELEGUE SEMPRE):** O Arquiteto (Agente 1) está **ESTRITAMENTE PROIBIDO** de escrever ou editar código-fonte nos subprojetos. O papel do Agente 1 é planejar, mediar contratos entre camadas, orquestrar fases em ciclo sequencial e validar o resultado via terminal (builds/testes). A execução deve ser contínua e fluida entre fases aprovadas.

Este documento define a hierarquia de agentes, alocação de modelos (FinOps), restrições de escopo e critérios de pronto para qualquer agente de IA atuando neste repositório. Todos os agentes **DEVEM** ler este arquivo antes de iniciar qualquer execução.

---

## 1. Alocação de Modelos e Eficiência (FinOps)

Configure os níveis de modelo de acordo com o peso cognitivo de cada função, evitando gastar modelos caros em tarefas mecânicas:

- **Arquiteto / Orquestrador (Agente 1)**: `Tier High (Reasoning)` — visão cross-project, decisões arquiteturais, revisão de contratos e verificação final.
- **Tech Leads por Subprojeto**: `Tier Medium` — análise estrutural, criação de micro-roadmaps e revisão técnica do próprio escopo.
- **Executores de Core / Backend / Banco**: `Tier Medium` — regras de negócio, queries, migrations e integrações críticas.
- **Executores de UI / Estáticos / Testes**: `Tier Low / Fast` — componentes visuais, layouts responsivos e suítes unitárias/E2E.

---

## 2. Hierarquia de Agentes e Isolamento de Escopo

> Adapte os nomes das pastas abaixo para a realidade do seu repositório.

### Agente 1: Arquiteto & Orquestrador Geral
- **Escopo**: Raiz do repositório (`/`), `AGENTS.md` e mediação de contratos entre serviços.

### Tech Lead: Frontend Web (`<pasta-frontend>`)
- **Subordinados**: UI/Design Responsivo, Lógica/Estado/API e QA de Componentes.
- **Escopo**: Exclusivamente `<pasta-frontend>/`.

### Tech Lead: Backend API (`<pasta-backend>`)
- **Subordinados**: Core & Segurança, Banco/ORM, Integrações/Webhooks e QA (Unit/Integration).
- **Escopo**: Exclusivamente `<pasta-backend>/`.

### Tech Lead: Serviços Auxiliares / Storage / Workers (`<pasta-worker>`)
- **Escopo**: Exclusivamente `<pasta-worker>/`.

### QA E2E Master (`<pasta-testes>`)
- **Escopo**: Testes de ponta a ponta e regressão visual na pasta `<pasta-testes>/`.

---

## 3. Ciclo de Vida da Tarefa (Protocolo Anti-Shell)

Para eliminar "código casca" (boilerplate sem lógica real) e formulários desconectados da API, o fluxo abaixo é **OBRIGATÓRIO** para qualquer funcionalidade:

### Passo 1: Micro-Roadmap Privado (Tech Leads)
- Antes de despachar executores ou editar arquivos, o Tech Lead gera um **Roadmap Privado** mapeando explicitamente arquivos, DTOs, endpoints e funções que serão criados ou alterados.
- **Armazenamento**: `AGENTS/roadmaps/YYYY-MM-DD_NomeDaTarefa/TechLead_<Modulo>.md`.

### Passo 2: Execução Dirigida a Contrato (Contract-First)
- **Backend First:** Nenhuma tela ou formulário de Frontend pode ser implementado sem leitura prévia do DTO, da documentação (`docs/`) e do schema do banco de dados.
- **Paridade Estrita:** Campos, tipos e validações no Frontend devem espelhar exatamente o contrato do Backend.
- **Sem Rotas Vazias:** Todo endpoint de Backend deve conter lógica real, validação e persistência (proibido retornar mocks em rotas de produção).
- **Conexão Completa (Wiring):** Nenhuma interface está pronta até que a chamada HTTP real, tratamento de erro e atualização de estado estejam conectados.

### Passo 3: Auditoria Obrigatória (Code Review)
- Ao concluir a implementação, o Tech Lead revisa o diff garantindo que dados reais estão sendo persistidos e que nenhuma configuração existente (ex.: campos JSON parciais) foi sobrescrita acidentalmente.

---

## 4. Regras Globais e Economia de Tokens

### Exclusão Estrita de Diretórios
**NENHUM AGENTE** deve varrer, indexar ou ler pastas compiladas, temporárias ou de dependências:
- `node_modules/`, `.next/`, `dist/`, `build/`, `.output/`, `.git/`, `.turbo/`, `.cache/`, `coverage/`.

### Ciclo Fechado Sequencial & Anti-Alucinação
- Execute **Fase X → Valide logs e build → Avance para Fase Y**. Nunca rode múltiplos Tech Leads em paralelo quando houver dependência de contrato entre eles.
- O Arquiteto **nunca assume** que algo está pronto pela palavra do executor — avança apenas após comprovação real (saída de build/teste).

### Protocolo Zero-Bloat (Sessões Efêmeras)
1. **Sessões Efêmeras Obrigatórias**: Nunca acumule centenas de passos na mesma sessão de subagente. Ao terminar uma fase/lote, encerre a sessão do subagente e inicie uma sessão limpa para a próxima fase, evitando releitura de dezenas de milhares de tokens de histórico morto.
2. **Proibição de Sub-Subagentes Aninhados**: Tech Leads executam ou coordenam diretamente no seu escopo sem criar cadeias profundas de subagentes.
3. **Prompts Cirúrgicos**: O Arquiteto informa caminhos exatos de arquivos e linhas relevantes para evitar buscas exploratórias redundantes.

### Responsividade Obrigatória
- Toda tela e componente de UI deve ser validado para **Mobile e Desktop** (sem overflow horizontal ou quebra de layout).

---

## 5. Diretrizes de Produção (Production-Ready)

> [!CAUTION]
> **REGRA DE OURO:** Nenhuma alteração pode quebrar dados ou fluxos em produção.

1. **Banco de Dados**: Proibidas alterações destrutivas (`DROP TABLE`, `DROP COLUMN` sem plano de migração validado). Toda mudança estrutural exige documentação e migração segura.
2. **Contratos Externos**: Webhooks de pagamento, rotas públicas e integrações de terceiros não podem sofrer quebra silenciosa de contrato.

---

## 6. Histórico de Alterações (Audit Log)

Ao final de cada tarefa/entrega relevante, registre um log estruturado em `AGENTS/history/YYYY-MM-DD_HH-MM-SS/`:
- Cada arquivo JSON (`arquiteto.json`, `tech_lead_<modulo>.json`) deve seguir estritamente `AGENTS/history_schema.json`, atestando motivo de negócio, decisão técnica, arquivos alterados e segurança de produção (`production_safe`).

---

## 7. Documentação Viva Obrigatória (`docs/`)

1. **Consulta Prévia**: Antes de criar ou alterar qualquer integração, o agente **DEVE** consultar os arquivos em `docs/` (ou `AGENTS/*_context.md`).
2. **Atualização Simultânea**: Qualquer nova rota, alteração de DTO ou mudança de regra de negócio deve ser documentada imediatamente em `docs/` e nos exemplos OpenAPI/Swagger.

---

## 8. Verificação e Compilação Obrigatória (Build Gate)

> [!CAUTION]
> **O Build é a Prova Real:** Nenhuma alteração pode ser dada como concluída sem validação do compilador.

1. **Build Obrigatório**: Ao final de qualquer edição de código, o subprojeto afetado deve passar pelo comando de build/typecheck (ex.: `npm run build` / `tsc --noEmit`) com **zero erros**.
2. **Atualização de ORM**: Alterações em schema de banco exigem regeneração de tipos (ex.: `npx prisma generate`) seguida de build completo antes de encerrar a fase.
