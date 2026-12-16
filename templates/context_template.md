# Contexto Técnico — `<Nome do Subprojeto / Módulo>`

> Arquivo vivo de referência rápida para evitar buscas exploratórias redundantes. Atualize sempre que o módulo mudar de estrutura.

## 1. Stack & Comandos
- **Diretório:** `<caminho-relativo/>`
- **Stack:** `<ex: NestJS v11 / Next.js 16 / PostgreSQL + Prisma>`
- **Build de Verificação:** `<ex: npm run build>`
- **Testes:** `<ex: npm test>`

## 2. Arquitetura de Pastas Relevante
- `<src/modules/>`: `<responsabilidade>`
- `<src/dto/>`: `<responsabilidade>`
- `<docs/>`: `<contratos de API>`

## 3. Regras Críticas e Armadilhas Conhecidas
- `<ex: Sempre preservar chaves existentes em campos JSON ao atualizar configurações parciais.>`
- `<ex: Rotas estáticas/específicas devem ser declaradas antes de rotas parametrizadas (:id).>`
- `<ex: Nunca expor credenciais/tokens internos em endpoints públicos.>`
