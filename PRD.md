# PRD — Sistema de Gestão de Estoque

## 1. Visão Geral
Aplicativo desktop leve e offline-first para controle rápido de peças e insumos de bancada em uma loja de manutenção de computadores.

## 2. Stack Definida
- **Platform:** Tauri v2 (Desktop)
- **Frontend:** React + TypeScript + Vite + Zustand
- **UI/UX:** Tailwind CSS + shadcn/ui + Motion
- **Database:** SQLite embutido (arquivo local `.db`)

## 3. Registro de Features (Escopo)

### Fase 1: MVP (O Básico Essencial)
- [ ] **F01 - Cadastro de Itens:** Criar, editar e listar peças/insumos com nome, SKU/código, categoria, unidade e estoque mínimo.
- [ ] **F02 - Entrada de Estoque:** Registrar chegada de itens somando ao saldo atual com campo de observação (ex: fornecedor/nota).
- [ ] **F03 - Baixa / Gasto de Itens:** Registrar saída de itens subtraindo do saldo atual com campo obrigatório de serventia/destino (ex: OS #123, uso interno).
- [ ] **F04 - Alertas de Estoque Baixo:** Destaque visual na listagem quando `saldo_atual <= estoque_minimo`.
- [ ] **F05 - Histórico de Movimentações:** Log cronológico e filtrável de todas as entradas e saídas.

### Fase 2: Melhorias Futuras (Backlog)
- [ ] **F06 - Exportação/Backup:** Botão para exportar inventário em CSV e copiar arquivo `.db`.
- [ ] **F07 - Controle Financeiro:** Preço de custo e valor de revenda por item.
