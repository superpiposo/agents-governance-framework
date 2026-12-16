# AGENTS & Docs Governance Framework

Um framework opinativo, agnóstico de stack e testado em produção para **governança, economia de tokens e controle arquitetural de agentes de IA** em projetos de software reais.

> Nascido da necessidade prática de manter codebases multi-serviço em produção sem perder o controle da arquitetura, sem "código casca" e sem estourar a janela de contexto dos modelos.

---

## O problema que ele resolve

Ao usar agentes de IA em repositórios reais, quatro falhas acontecem com frequência:

1. **Código Casca (Shell Code):** telas com formulários desconectados da API ou endpoints que retornam mocks.
2. **Quebra de Contrato:** frontend inventa campos que não existem no DTO do backend nem no schema do banco.
3. **Context Bloat (Desperdício de Tokens):** sessões longas acumulam mais de 100k tokens de histórico morto, encarecem a execução e fazem o agente esquecer regras iniciais.
4. **Falso "Pronto":** o agente afirma que concluiu a tarefa sem ter compilado o projeto nem atualizado a documentação.

---

## Os 6 Pilares do Framework

1. **Hierarquia + FinOps de Modelos:** O **Arquiteto** (modelo de maior raciocínio) é **proibido de codar** — ele planeja, define contratos, orquestra e audita. **Tech Leads e Executores** rodam em modelos mais rápidos e baratos, isolados por subprojeto.
2. **Protocolo Anti-Shell (Contract-First):** Todo Tech Lead gera um micro-roadmap privado antes de editar código. Frontend só implementa formulários após ler o DTO e o schema real da API.
3. **Protocolo Zero-Bloat:** Sessões de subagentes são **efêmeras** (encerradas ao fim de cada fase), sub-subagentes aninhados são proibidos, pastas compiladas (`node_modules`, `.next`, `dist`, `build`) são ignoradas e prompts apontam caminhos exatos.
4. **Documentação Viva (`docs/`):** Consultar contratos antes de alterar código e atualizar rotas/DTOs/Swagger na mesma entrega — eliminando a "amnésia" entre sessões.
5. **Build como Prova Real:** Nenhuma etapa é dada como concluída sem `build` / `typecheck` (e geração de tipos do ORM, quando aplicável) passando com código de saída `0` e sem alterações destrutivas em banco de produção.
6. **Audit Log em JSON Schema:** Cada entrega registra um log estruturado (`AGENTS/history/`) validável contra `schemas/history_schema.json`.

---

## Estrutura do Repositório

```text
agents-governance-framework/
├── AGENTS.md                        # Constituição principal de governança dos agentes
├── README.md                        # Visão geral e guia rápido de adoção
├── LICENSE                          # Licença MIT
├── .gitignore
├── schemas/
│   └── history_schema.json          # JSON Schema padrão para logs de auditoria
└── templates/
    ├── roadmap_template.md          # Template de micro-roadmap privado (Anti-Shell)
    ├── context_template.md          # Template de contexto por subprojeto/módulo
    └── audit_log_example.json       # Exemplo de registro de auditoria pós-entrega
```

---

## Como usar no seu projeto (em 3 passos)

1. Copie `AGENTS.md` para a raiz do seu repositório e adapte a **Seção 2 (Subprojetos / Escopos)** para os módulos da sua aplicação (ex: `backend/`, `frontend/`, `mobile/`, `infra/`).
2. Crie a pasta `AGENTS/` no seu projeto com:
   - `AGENTS/history_schema.json` (copiado de `schemas/history_schema.json`)
   - `AGENTS/<modulo>_context.md` (usando `templates/context_template.md`)
   - `AGENTS/roadmaps/` e `AGENTS/history/`
3. Exija que qualquer sessão de agente comece lendo `AGENTS.md` e o `docs/` do módulo alvo antes de editar qualquer arquivo.

---

## Licença

Distribuído sob a licença **MIT**. Veja [LICENSE](./LICENSE) para mais detalhes.
