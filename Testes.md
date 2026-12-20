# Relatório de execução
 
| Item | Valor |
|---|---|
| Sistema / versão | ContaAki (pacote `sistema_de_gestao_financeira_cooperativas_ES-ContaAki`) |
| Data da execução | 20/12/2026 |
| Ferramenta | Playwright Test 1.63.0 (TypeScript), Chromium, 1 worker |
| **Banco de dados** | **MySQL 8.0.46** (pacote Ubuntu 24.04), utf8mb4 / `utf8mb4_0900_ai_ci`, `sql_mode` com STRICT_TRANS_TABLES; banco dedicado `contaaki_e2e`, recriado e migrado antes da execução |
| Aplicação | Front Expo Web exportado (`expo serve`, porta 8081) + API Django 5.2 (porta 8000), Python 3.12, Node 22 |
| Duração | 244 s |
| Responsável | Bernardo |
 
## Resumo
 
| Executados | Não executados | Aprovados | Reprovados | Instáveis (flaky) |
|---|---|---|---|---|
| 41 | 0 | 39 | 2 | 0 |
 
**Critério de aceitação dos testes:** Parcial. Há 1 defeito aberto (DEF-01), que reprova CT39 e CT41.
  
## Resultado por caso (MySQL)
 
| CT | Descrição | Resultado | Duração (s) | Evidência |
|---|---|---|---|---|
| CT01 | Validar cadastro válido seguido de login | ✅ Aprovado | 5.6 | [captura](../../e2e/evidencias/artefatos/autenticacao-auth-ST01---A-0605b--e-login-com-a-conta-criada-chromium/test-finished-1.png) |
| CT02 | Rejeitar senha e confirmação divergentes | ✅ Aprovado | 1.0 | [captura](../../e2e/evidencias/artefatos/autenticacao-auth-ST01---A-0627c-enha-e-confirmação-divergem-chromium/test-finished-1.png) |
| CT03 | Rejeitar senha com 7 caracteres | ✅ Aprovado | 1.0 | [captura](../../e2e/evidencias/artefatos/autenticacao-auth-ST01---A-98c18-da-limite-inferior-externo--chromium/test-finished-1.png) |
| CT04 | Aceitar senha com 8 caracteres | ✅ Aprovado | 5.0 | [captura](../../e2e/evidencias/artefatos/autenticacao-auth-ST01---A-bc1be-ta-limite-inferior-interno--chromium/test-finished-1.png) |
| CT05 | Rejeitar e-mail já cadastrado | ✅ Aprovado | 1.2 | [captura](../../e2e/evidencias/artefatos/autenticacao-auth-ST01---A-6c0fb-l-já-cadastrado-é-rejeitado-chromium/test-finished-1.png) |
| CT06 | Negar login com senha incorreta | ✅ Aprovado | 1.5 | [captura](../../e2e/evidencias/artefatos/autenticacao-auth-ST01---A-e60bb-om-senha-incorreta-é-negado-chromium/test-finished-1.png) |
| CT07 | Negar login com e-mail não cadastrado | ✅ Aprovado | 1.3 | [captura](../../e2e/evidencias/artefatos/autenticacao-auth-ST01---A-20184-ail-não-cadastrado-é-negado-chromium/test-finished-1.png) |
| CT08 | Encerrar sessão e bloquear rota protegida | ✅ Aprovado | 5.4 | [captura](../../e2e/evidencias/artefatos/autenticacao-auth-ST01---A-f3140-rotegida-não-abre-sem-login-chromium/test-finished-1.png) |
| CT09 | Registrar entrada com milhar | ✅ Aprovado | 5.5 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-37ad2-ilhar-1-200-30-é-registrada-chromium/test-finished-1.png) |
| CT10 | Saída reduz o saldo (cenário do README) | ✅ Aprovado | 5.9 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-f85c0-nário-do-README-R-1-140-10--chromium/test-finished-1.png) |
| CT11 | Rejeitar valor 0 | ✅ Aprovado | 5.1 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-aed1a-do-limite-inferior-externo--chromium/test-finished-1.png) |
| CT12 | Aceitar valor 0,01 | ✅ Aprovado | 5.4 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-d6ca0-to-limite-inferior-interno--chromium/test-finished-1.png) |
| CT13 | Rejeitar valor com 3 casas decimais | ✅ Aprovado | 5.2 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-21816--decimais-0-001-é-rejeitado-chromium/test-finished-1.png) |
| CT14 | Rejeitar valor não numérico | ✅ Aprovado | 5.2 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-abe46-ão-numérico-abc-é-rejeitado-chromium/test-finished-1.png) |
| CT15 | Rejeitar valor negativo | ✅ Aprovado | 5.1 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-3d794-or-negativo--10-é-rejeitado-chromium/test-finished-1.png) |
| CT16 | Rejeitar descrição vazia | ✅ Aprovado | 5.1 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-87d90-Descrição-vazia-é-rejeitada-chromium/test-finished-1.png) |
| CT17 | Rejeitar categoria não escolhida | ✅ Aprovado | 5.1 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-84243-a-não-escolhida-é-rejeitada-chromium/test-finished-1.png) |
| CT18 | Editar saída recalcula o saldo | ✅ Aprovado | 5.9 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-d11a3-ançamento-recalcula-o-saldo-chromium/test-finished-1.png) |
| CT19 | Excluir saída com confirmação | ✅ Aprovado | 5.8 | [captura](../../e2e/evidencias/artefatos/extrato-extrato-ST02---Ent-ae85a-confirmação-devolve-o-saldo-chromium/test-finished-1.png) |
| CT20 | Alvo de 120,40 com gasto de 60,20 (cenário do README) | ✅ Aprovado | 6.1 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-5b411-o-limite-cenário-do-README--chromium/test-finished-1.png) |
| CT21 | Gasto igual ao limite continua dentro | ✅ Aprovado | 6.0 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-7ddb5-te-limite-superior-interno--chromium/test-finished-1.png) |
| CT22 | Gasto 0,01 acima do limite | ✅ Aprovado | 6.9 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-cc103-01-limite-superior-externo--chromium/test-finished-1.png) |
| CT23 | Rejeitar limite 0 | ✅ Aprovado | 5.8 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-76e1a-CT23---Limite-0-é-rejeitado-chromium/test-finished-1.png) |
| CT24 | Rejeitar alvo sem categoria | ✅ Aprovado | 5.7 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-5fa91-o-sem-categoria-é-rejeitado-chromium/test-finished-1.png) |
| CT25 | Definir planejamento mensal | ✅ Aprovado | 5.8 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-92a78-0-00-limite-geral-1-300-00--chromium/test-finished-1.png) |
| CT26 | Gastos 0,01 acima do limite geral | ✅ Aprovado | 6.2 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-559ee--sinalizam-Acima-do-limite--chromium/test-finished-1.png) |
| CT27 | Rejeitar planejamento com valor negativo | ✅ Aprovado | 5.5 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-d8752--valor-negativo-é-rejeitado-chromium/test-finished-1.png) |
| CT28 | Excluir alvo preserva lançamentos | ✅ Aprovado | 7.1 | [captura](../../e2e/evidencias/artefatos/alvo-alvo-ST03---Alvos-e-p-918d4-a-e-preserva-os-lançamentos-chromium/test-finished-1.png) |
| CT29 | Criar cofrinho válido | ✅ Aprovado | 5.4 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-d60f7-00-00-saldo-inicial-R-0-00--chromium/test-finished-1.png) |
| CT30 | Rejeitar cofrinho sem nome | ✅ Aprovado | 5.5 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-7ebc9-frinho-sem-nome-é-rejeitado-chromium/test-finished-1.png) |
| CT31 | Rejeitar cofrinho com objetivo 0 | ✅ Aprovado | 5.0 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-d07c6-nho-com-valor-0-é-rejeitado-chromium/test-finished-1.png) |
| CT32 | Adicionar 100,00 ao cofrinho | ✅ Aprovado | 6.7 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-4ffe5-ardado-e-entra-no-histórico-chromium/test-finished-1.png) |
| CT33 | Retirar exatamente o saldo | ✅ Aprovado | 6.9 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-f31c5-ho-limite-superior-interno--chromium/test-finished-1.png) |
| CT34 | Retirar 0,01 acima do saldo | ✅ Aprovado | 6.9 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-2e2aa-do-limite-superior-externo--chromium/test-finished-1.png) |
| CT35 | Rejeitar movimentação de valor 0 | ✅ Aprovado | 6.4 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-12f3c-tar-com-valor-0-é-rejeitado-chromium/test-finished-1.png) |
| CT36 | Atingir o objetivo | ✅ Aprovado | 6.9 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-01d44-xibe-a-mensagem-de-parabéns-chromium/test-finished-1.png) |
| CT37 | Retirada bloqueada com saldo zero | ✅ Aprovado | 6.0 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-e6e51-ossível-botão-desabilitado--chromium/test-finished-1.png) |
| CT39 | Excluir conta com senha correta (conta com lançamento) | ❌ Reprovado | 16.0 | [captura](../../e2e/evidencias/artefatos/conta-conta-ST05---Excluir-70990-rreta-conta-com-lançamento--chromium/test-failed-1.png) |
| CT40 | Rejeitar exclusão com senha incorreta | ✅ Aprovado | 6.0 | [captura](../../e2e/evidencias/artefatos/conta-conta-ST05---Excluir-94209-senha-incorreta-é-rejeitado-chromium/test-finished-1.png) |
| CT41 | Excluir conta que possui subcategoria | ❌ Reprovado | 15.7 | [captura](../../e2e/evidencias/artefatos/conta-conta-ST05---Excluir-3ab43-nta-que-possui-subcategoria-chromium/test-failed-1.png) |
| CT38 | Integração cofrinho × extrato (cenário do README) | ✅ Aprovado | 7.6 | [captura](../../e2e/evidencias/artefatos/cofrinho-cofrinho-ST04---C-6328f-040-10-e-aparece-no-extrato-chromium/test-finished-1.png) |
 
## Falhas identificadas
 
### DEF-01 — Excluir conta não funciona no MySQL (HTTP 500)  ·  Severidade: alta
 
- **Casos que falharam:** CT39, CT41. O teste de backend já existente `finance.test_integracao.IntegracaoTest.test_perfil_e_exclusao_com_vinculos` também falha no MySQL (erro) e passa no SQLite.
- **Como reproduzir:** criar uma conta, abrir *Configurações → Excluir minha conta*, informar a senha correta e confirmar. Equivale a `DELETE /api/auth/perfil/` com `{"confirmar": true, "senha": "..."}`.
- **Resultado esperado:** conta e dados apagados, retorno ao login (HU05/CA02).
- **Resultado obtido:** a API responde **500**; a tela permanece em Configurações e a conta continua existindo. Na execução, o banco terminou com as contas de CT39 e CT41 ainda presentes.
- **Erro do banco:** `IntegrityError 1451 — Cannot delete or update a parent row: a foreign key constraint fails` (`finance_categoria` → `finance_usuario`).
- **Alcance:** afeta **qualquer usuário**, pois toda conta nova recebe 15 categorias padrão, 2 delas subcategorias (com `pai`). Reproduzido com uma conta recém-criada, sem nenhum lançamento. Um usuário criado diretamente no ORM sem subcategorias foi excluído normalmente.
- **Causa provável (hipótese, não confirmada no código-fonte):** `Categoria.pai` usa `on_delete=RESTRICT` (auto-referência) e a exclusão em cascata do usuário tenta remover o usuário antes das categorias. O SQLite adia a checagem de chaves estrangeiras até o fim da transação e por isso passa; o InnoDB checa na hora.
- **Sugestão:** em `perfil()` (`backend/finance/api/contas.py`), apagar explicitamente metas, movimentações e categorias (filhas antes das pais) antes de `request.user.delete()`, ou rever o `RESTRICT`. Reteste: CT39, CT41 e o teste de backend acima.
- **Evidências:** capturas e `trace.zip` em `e2e/evidencias/artefatos/` (pastas `conta-…`); abrir o trace com `npx playwright show-trace`.
 
## Verificações complementares
 
| Verificação | MySQL 8.0 |
|---|---|---|
| Testes do backend (`manage.py test`, 30 testes) | 29 OK, **1 erro** (DEF-01) | 30 OK |
| Contagem direta no banco após os E2E | 38 contas, 21 lançamentos, 8 cofrinhos, conforme o esperado (41 casos menos CT02, CT03 e CT07, que não criam conta) | — |
