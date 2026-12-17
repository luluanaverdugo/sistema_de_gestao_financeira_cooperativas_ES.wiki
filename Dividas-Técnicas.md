# Dívidas Técnicas (DT) — Projeto ContaAki

* **Equipe:** Luana Verdugo, Rafael Henrique e Bernardo Cesar
* **Repositório:** https://github.com/luluanaverdugo/sistema_de_gestao_financeira_cooperativas_ES
* **Quadro Kanban:** https://github.com/users/luluanaverdugo/projects/2
* **Semestre:** 2026.2

> Esta página registra as Dívidas Técnicas (DT) **intencionais** (decisões conscientes tomadas para viabilizar o MVP no prazo) e **não intencionais** (desvios ou omissões identificados durante a implementação e revisão), seguindo a classificação exigida na disciplina de Engenharia de Software.

---

## 📊 Quadro Resumo de Dívidas Técnicas

| ID | Dívida Técnica (DT) | Tipo / Classificação | Origem | Impacto | Situação Atual | Tarefa no Kanban |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DT-01** | **Endpoint/fluxo de cadastro de novos usuários (RF01/UC01) pendente no back-end** | Requisitos / Back-end | Intencional | Alto | **Em andamento** | `[DT-01] Finalizar cadastro de novos usuários no back-end` |
| **DT-02** | **Uso de `parseFloat` / ponto flutuante nos cálculos do front-end (RNF03)** | Código / Requisitos | Não intencional | Médio | **Em andamento** | `[DT-02] Substituir cálculos em float por centavos inteiros` |
| **DT-03** | **Ausência de testes automatizados no front-end para Contexts e regras (RNF07)** | Testes | Intencional | Alto | **Pendente** | `[DT-03] Criar testes unitários com Jest para Contexts` |
| **DT-04** | **Requisitos de acessibilidade no app (ajuste de fonte - RNF12)** | Requisitos / Interface | Não intencional | Médio | **Em andamento** | `[DT-04] Adicionar ajuste de fonte em Configurações` |
| **DT-05** | **Validação e tratamento de erros de rotas e arquivos no Expo Router** | Código / Infraestrutura | Não intencional | Baixo | **Tratada/Paga** | `[DT-05] Corrigir imports, ordem de Providers e rotas` |

---

## 📝 Detalhamento das Dívidas Técnicas

### DT-01 — Cadastro de novos usuários (RF01 / UC01) pendente no back-end
* **Tipo:** Dívida de Requisitos / Back-end (Intencional)
* **Descrição:** O back-end e a integração com o app estão concluídos para as demais funcionalidades, mas ainda falta finalizar a rota e a lógica de **cadastro de novos usuários (RF01 / HU01 / UC01)** — incluindo validação de e-mail único, confirmação de senha, hash criptográfico (RNF09) e inicialização das categorias padrão.
* **Situação:** Em andamento
* **Ação de tratamento:** Finalizar o endpoint `POST /auth/register` no back-end, validar as regras de negócio de UC01 e integrá-lo à tela de cadastro no app.

### DT-02 — Precisão monetária com ponto flutuante (`parseFloat`) no front-end
* **Tipo:** Dívida de Código / Requisitos (Não intencional)
* **Descrição:** O requisito não funcional **RNF03** exige o uso de tipos numéricos de ponto fixo (`DECIMAL(12,2)`) para evitar erros de arredondamento. No front-end, as entradas de valores ainda utilizam `parseFloat` e `Math.round(valor * 100) / 100`, o que reduz parte do problema, mas pode gerar inconsistências em somatórios complexos no JavaScript.
* **Situação:** Em andamento (tratamento parcial aplicado em `caixinha-detalhe.tsx`, `extrato.tsx` e `alvo.tsx` com teclado `decimal-pad` e arredondamento)
* **Ação de tratamento:** Centralizar a manipulação monetária em uma função utilitária operando exclusivamente em centavos (inteiros) ou adotar biblioteca decimal (`decimal.js`).

### DT-03 — Ausência de Testes Automatizados no front-end
* **Tipo:** Dívida de Testes (Intencional)
* **Descrição:** O requisito **RNF07** prevê testes unitários e de integração (*Vitest/Jest + Supertest*). Até o momento, as validações no aplicativo mobile foram realizadas apenas de forma manual no Expo Go.
* **Situação:** Pendente
* **Ação de tratamento:** Especificar casos de teste para `FinancasContext` e `CofrinhoContext` (cálculo de saldo, bloqueio de retirada maior que o saldo da caixinha e validação de limite nos alvos) e automatizá-los com Jest.

### DT-04 — Acessibilidade e ajuste de tamanho de texto (RNF12)
* **Tipo:** Dívida de Requisitos / Interface (Não intencional)
* **Descrição:** O **RNF11** foi atendido na tela de **Alvos** (cores verde/vermelho acompanhadas das mensagens *"Parabéns! Você está abaixo do seu limite esperado!"* e *"O seu limite está acima do esperado!"*). Porém, o **RNF12** (opção de ajuste de tamanho de texto) ainda não foi implementado.
* **Situação:** Em andamento
* **Ação de tratamento:** Implementar a opção de escala de fonte na tela de **Configurações** integrada a um contexto global de acessibilidade.

### DT-05 — Configuração de Providers, Imports e Rotas no Expo Router
* **Tipo:** Dívida de Código / Infraestrutura (Não intencional)
* **Descrição:** Durante o desenvolvimento ocorreram erros de resolução de módulo (`../context/CofrinhoContext`), inversão de ordem entre `FinancasProvider` e `CofrinhoProvider` no `_layout.tsx` (`useFinancas` indefinido) e rotas ausentes ou sem `onPress`.
* **Situação:** Tratada/Paga
* **Ação de tratamento:** Corrigido com a criação dos arquivos nos caminhos corretos, envolvimento de `<CofrinhoProvider>` dentro de `<FinancasProvider>` no `src/app/_layout.tsx` e conexão de todas as rotas (`/home`, `/cofrinho`, `/caixinha-detalhe`, `/extrato` e `/alvo`).