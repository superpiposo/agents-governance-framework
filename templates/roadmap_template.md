# Micro-Roadmap: `<Nome da Tarefa>`

- **Responsável:** Tech Lead `<Módulo>`
- **Data:** `YYYY-MM-DD`
- **Objetivo:** `<Resumo objetivo em 1-2 frases>`

---

## 1. Contratos & Fontes Consultadas
- Schema / Entidades lidas: `<ex: prisma/schema.prisma>`
- Documentação / DTOs lidos: `<ex: docs/api.md, src/users/dto/CreateUserDto.ts>`

## 2. Arquivos Planejados

| Ação | Caminho do Arquivo | Responsabilidade |
| :--- | :--- | :--- |
| Criar | `<caminho/arquivo.ts>` | `<descrição objetiva>` |
| Alterar | `<caminho/outro.tsx>` | `<descrição objetiva>` |

## 3. Fluxo de Integração (Anti-Shell)
- [ ] Endpoint/serviço com validação real e persistência em banco
- [ ] Frontend conectado ao endpoint real (sem mocks)
- [ ] Responsividade validada (Mobile e Desktop)
- [ ] Documentação (`docs/` / Swagger) atualizada

## 4. Critério de Pronto (Build Gate)
- Comando executado: `<ex: npm run build>`
- Resultado esperado: código de saída `0`, zero erros de tipagem.
