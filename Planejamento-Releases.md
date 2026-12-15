# Alocação de Requisitos por Release e Sprint — ContaAki

> *Nota: Este planejamento reflete o cronograma de 4 semanas do MVP do **ContaAki** (Equipe: Luana Verdugo, Rafael Henrique e Bernardo Cesar), considerando a priorização entre Prioridade 1 (Módulos M1, M2 e M3) e Prioridade 2 (Módulo M4), além das dependências técnicas e da capacidade de entrega da equipe. Atualizações de escopo serão registradas no histórico desta página.*

---

## 🚀 Release 1 — Versão Funcional Inicial (Core MVP: Contas e Categorias)
**Objetivo:** Estruturar a base arquitetural da aplicação (React/TS + Node/TS/Prisma + PostgreSQL) e entregar o fluxo essencial de autenticação, perfil acessível e gestão hierárquica de categorias/subcategorias (Módulos M1 e M3).

### Sprint R1 (Duração: 1 semana)
| ID (RF / HU) | História de Usuário / Requisito | Tipo | Prioridade | Complexidade | Responsável | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RNF01 / RNF03 / RNF07** | Configuração do ambiente, banco PostgreSQL (`NUMERIC(12,2)`), estrutura modular (SPA + API REST) e deploy inicial | Arquitetura / Infra | Alta | Média | Equipe ContaAki | Planejado |
| **HU01 / RF01** | Como novo usuário, quero criar uma conta informando nome completo, e-mail, senha e confirmação de senha, com inicialização das categorias padrão | Implementação | Alta | Média | Bernardo Cesar | Planejado |
| **HU02 / RF02 / RNF09** | Como usuário cadastrado, quero fazer login com e-mail e senha (hash seguro) e encerrar minha sessão com segurança (JWT) | Implementação | Alta | Média | Bernardo Cesar | Planejado |
| **HU03 / RF03** | Como usuário que esqueceu sua senha, quero recuperar o acesso à minha conta por e-mail para voltar a utilizar o sistema sem perder registros | Implementação | Alta | Média | Rafael Henrique | Planejado |
| **HU04 / RF04 / RF05 / RNF12** | Como usuário, quero atualizar dados pessoais, ajustar o tamanho do texto (acessibilidade) e poder excluir minha conta com confirmação explícita | Implementação | Alta | Baixa | Luana Verdugo | Planejado |
| **HU09 / RF11 / RF12** | Como usuário, quero cadastrar, listar e renomear categorias de entrada e categorias/subcategorias de saída mantendo o vínculo histórico | Implementação | Alta | Média | Luana Verdugo | Planejado |
| **HU10 / RF13** | Como usuário, quero ser alertado e impedido de excluir categorias/subcategorias que possuam movimentações, subcategorias filhas ou metas vinculadas | Implementação | Alta | Média | Rafael Henrique | Planejado |

---

## 📈 Release 2 — Expansão e Consolidação (Movimentações e Extrato)
**Objetivo:** Entregar o núcleo operacional do ContaAki (Módulo M2), permitindo registrar entradas e saídas, consultar e filtrar o extrato por período/tipo e editar ou excluir lançamentos com recálculo imediato.

### Sprint 1R2 (Duração: 1 semana)
| ID (RF / HU) | História de Usuário / Requisito | Tipo | Prioridade | Complexidade | Responsável | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU05 / RF06** | Como usuário, quero cadastrar uma entrada financeira informando descrição, categoria, valor positivo, data, forma de recebimento e banco opcional | Implementação | Alta | Média | Rafael Henrique | Planejado |
| **HU06 / RF07** | Como usuário, quero cadastrar uma saída financeira informando descrição, categoria/subcategoria, valor positivo, data, forma de pagamento (incluindo cartão de crédito) e banco opcional | Implementação | Alta | Média | Rafael Henrique | Planejado |
| **BUG-R1** | Reserva de capacidade para correção de defeitos identificados na validação da Release 1 | Correção de Defeitos | Alta | Baixa | Equipe ContaAki | Planejado |

### Sprint 2R2 (Duração: 1 semana)
| ID (RF / HU) | História de Usuário / Requisito | Tipo | Prioridade | Complexidade | Responsável | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU07 / RF08 / RF09 / RNF11** | Como usuário, quero visualizar meu extrato mensal com totais de entradas, saídas e saldo (indicação visual e textual), filtrando por mês/ano e por tipo com subtotais por categoria | Implementação | Alta | Alta | Luana Verdugo | Planejado |
| **HU08 / RF10 / RNF04** | Como usuário, quero visualizar detalhes, editar e excluir (com confirmação) qualquer entrada ou saída registrada, recalculando totais e saldos imediatamente | Implementação | Alta | Média | Bernardo Cesar | Planejado |
| **DT-01** | Refinamento de validações de formulários (Zod), responsividade mobile-first e tratamento padronizado de erros na API | Dívida Técnica | Média | Baixa | Luana Verdugo | Planejado |
| **BUG-1R2** | Correção de defeitos identificados nos testes de cadastro de movimentações da Sprint 1R2 | Correção de Defeitos | Alta | Baixa | Equipe ContaAki | Planejado |

---

## 🏁 Release 3 — Estabilização Final e Entrega do MVP (Planejamento e Metas)
**Objetivo:** Implementar o Módulo M4 (Prioridade 2 — Planejamento e Metas Mensais de Gastos), consolidar os limites sem dupla contagem, eliminar dívidas técnicas e estabilizar o MVP para a entrega final.

### Sprint 1R3 (Duração: 1 semana)
| ID (RF / HU) | História de Usuário / Requisito | Tipo | Prioridade | Complexidade | Responsável | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HU11 / RF14 / RF18** | Como usuário, quero criar, editar e excluir (com confirmação) o planejamento financeiro de um mês/ano (renda estimada e limite geral), preservando o histórico de meses anteriores | Implementação | Média | Média | Bernardo Cesar | Planejado |
| **HU12 / RF15 / RF16 / RF17** | Como usuário, quero definir limites mensais por categoria ou subcategoria (com consolidação automática sem dupla contagem) e acompanhar o progresso visual e textual | Implementação | Média | Alta | Luana Verdugo / Rafael Henrique | Planejado |
| **DT-02 / RNF07** | Testes automatizados das regras financeiras críticas (Vitest/Supertest), ajustes de acessibilidade (WCAG) e revisão final da documentação | Dívida Técnica | Média | Média | Equipe ContaAki | Planejado |
| **BUG-R2** | Saneamento final de bugs e validação ponta a ponta antes da apresentação do MVP | Correção de Defeitos | Alta | Baixa | Equipe ContaAki | Planejado |