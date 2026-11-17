# Alocação de Requisitos por Release e Sprint

> *Nota: Este planejamento considera a prioridade de negócio, dependências técnicas entre módulos e a capacidade de entrega da equipe. Atualizações de escopo serão registradas no histórico desta página.*

---

## 🚀 Release 1 — Versão Funcional Inicial (Core MVP)
**Objetivo:** Entregar o fluxo principal funcionando de ponta a ponta (ex: autenticação, cadastro base e operação principal).

### Sprint R1 (Duração: 2 semanas)
| ID (RF / HU) | História de Usuário / Requisito | Tipo | Prioridade | Complexidade | Responsável | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU01 / RF01** | [Ex: Como usuário, quero me cadastrar no sistema...] | Implementação | Alta | Média | [Nome] | Em andamento |
| **HU02 / RF02** | [Ex: Como usuário, quero realizar login...] | Implementação | Alta | Baixa | [Nome] | A fazer |
| **HU03 / RF03** | [Ex: Funcionalidade principal do MVP...] | Implementação | Alta | Alta | [Nome] | A fazer |
| **RNF01** | [Ex: Configuração do ambiente, banco de dados e deploy inicial] | Arquitetura / Infra | Alta | Média | [Nome] | Concluído |

---

## 📈 Release 2 — Expansão e Consolidação
**Objetivo:** Ampliar as funcionalidades do MVP e corrigir falhas identificadas na validação da Release 1.

### Sprint 1R2 (Duração: 1 semana)
| ID (RF / HU) | História de Usuário / Requisito | Tipo | Prioridade | Complexidade | Responsável | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU04 / RF04** | [Ex: Como usuário, quero filtrar/visualizar relatórios...] | Implementação | Média | Média | [Nome] | Planejado |
| **HU05 / RF05** | [Ex: Como administrador, quero gerenciar...] | Implementação | Média | Média | [Nome] | Planejado |
| **BUG-R1** | Reserva de capacidade para correção de defeitos da Release 1 | Correção de Defeitos | Alta | Baixa | Equipe | Planejado |

### Sprint 2R2 (Duração: 1 semana)
| ID (RF / HU) | História de Usuário / Requisito | Tipo | Prioridade | Complexidade | Responsável | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU06 / RF06** | [Ex: Funcionalidade complementar...] | Implementação | Média | Alta | [Nome] | Planejado |
| **DT-01** | [Ex: Melhoria na validação de formulários / tratamento de erros] | Dívida Técnica | Média | Baixa | [Nome] | Planejado |
| **BUG-1R2** | Correção de defeitos identificados nos testes da Sprint 1R2 | Correção de Defeitos | Alta | Baixa | Equipe | Planejado |

---

## 🏁 Release 3 — Estabilização Final e Entrega do MVP
**Objetivo:** Concluir os requisitos restantes de menor dependência, eliminar dívidas técnicas e garantir a estabilidade para a entrega final.

### Sprint 1R3 (Duração: 1 semana)
| ID (RF / HU) | História de Usuário / Requisito | Tipo | Prioridade | Complexidade | Responsável | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU07 / RF07** | [Ex: Funcionalidade final / exportação / notificações] | Implementação | Baixa/Média | Baixa | [Nome] | Planejado |
| **DT-02** | Refatoração de código, ajustes de usabilidade (UI/UX) e documentação final | Dívida Técnica | Média | Baixa | Equipe | Planejado |
| **BUG-R2** | Saneamento final de bugs antes da apresentação do MVP | Correção de Defeitos | Alta | Baixa | Equipe | Planejado |