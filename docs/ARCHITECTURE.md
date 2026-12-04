# Arquitetura proposta
Status: planejamento; estrutura ainda não implementada.

```text
src/
  domain/pricing/       # fórmulas puras e validação
  features/calculator/  # entrada e resultados
  features/negotiation/ # desconto, canais e propostas
  features/history/     # histórico
  infrastructure/      # persistência e JSON versionado
  components/          # componentes acessíveis
tests/                 # testes de domínio e fluxos
docs/                  # documentação
```

## Princípios
- React + TypeScript; publicação estática.
- Domínio independente de React e armazenamento.
- Interface mobile-first, teclado e explicações progressivas.
- Dados locais; importação validada e exportação explícita.
- Separar modelo interno de custos do modelo de proposta ao cliente.
- Não incluir login, backend, estoque, cobrança ou integrações automáticas no MVP.
- Ferramentas de build e testes serão decididas antes da implementação.
