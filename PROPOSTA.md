# Proposta — App Verace

**Cliente:** Cervejaria Verace
**Apresentada em:** 17 de maio de 2026
**Validade da proposta:** 30 dias

---

## O que estamos propondo

A Verace tem hoje uma loja online robusta na Nuvemshop, um site institucional no WordPress, e vendas pelo iFood. Esta proposta é para construir um **web app próprio** em `app.vivaverace.com.br` — um aplicativo instalável no celular do consumidor, com a cara da marca Verace, focado em criar um canal direto de relacionamento e venda.

O app **não substitui** a loja Nuvemshop atual: ela continua sendo o motor de checkout e pagamento. O que ganha vida é uma experiência mobile premium, com programa de cashback próprio e comunicação por WhatsApp.

---

## Como a entrega é organizada

A proposta é dividida em **3 fases independentes**. Cada fase é fechada, entregue e paga separadamente. Você só prossegue para a próxima quando aprovar o que foi entregue. Isso reduz risco e te dá controle sobre o orçamento.

| Fase | O que entrega | Esforço |
|---|---|---|
| **1. App de vendas com checkout próprio** | App mobile (PWA) com catálogo, busca, carrinho **e checkout integrado** — cliente paga via PIX ou cartão sem sair do app. Pedido criado direto na Nuvemshop. | 150–230 horas |
| **2. Conta + Cashback + WhatsApp** | Cliente cria conta, acumula cashback a cada compra, recebe avisos por WhatsApp e **usa o cashback direto no carrinho** com 1 toque. | 120–175 horas |
| **3. Painel de gestão** | Painel admin onde a Verace gerencia clientes, regras de cashback, métricas e envia mensagens por WhatsApp. | 85–120 horas |
| **Total** | | **355–525 horas** |

---

## Fase 1 — App de vendas com checkout próprio

**Objetivo:** colocar no ar um app instalável, rápido, bonito, que mostra todo o portfólio Verace e **vende dentro do próprio app** — o cliente paga sem nunca sair pra outro site.

### O que está incluído

- App web instalável no celular (Progressive Web App)
- Funciona em qualquer celular com navegador moderno (iOS Safari, Android Chrome)
- Catálogo completo puxado automaticamente da Nuvemshop (estoque, preço e fotos sincronizam sozinhos)
- Telas: Início, Catálogo, Produto, Carrinho, **Checkout** (revisão, pagamento, confirmação), Busca
- **Pagamento dentro do app:** PIX (com QR code) e cartão de crédito
- **Pedido criado automaticamente na Nuvemshop** via API — aparece no painel admin igual aos pedidos do site, com estoque baixado e tudo
- Botão WhatsApp sempre visível para dúvidas
- Identidade visual da Verace adaptada para mobile (preto, teal, amarelo, tipografia da marca)
- Hospedagem profissional (Vercel), domínio `app.vivaverace.com.br` configurado

### Como funciona o pagamento

- Gateway base: **Nuvem Pago** (o mesmo que a loja Nuvemshop já usa hoje) acessado via API
- Se a Nuvemshop não expor a API do Nuvem Pago para apps externos, **fallback automático para Mercado Pago** (sem retrabalho — os 6–10h de spike de validação já estão orçados na Fase 1)
- Em ambos os casos, a tokenização do cartão é feita pelo próprio gateway — o app nunca toca nos dados sensíveis (PCI compliant por design)

### Esforço estimado: 150–230 horas
### Janela sugerida: 6 a 10 semanas

---

## Fase 2 — Conta + Cashback + WhatsApp

**Objetivo:** criar relacionamento direto. Cada compra acumula cashback. Cliente fala com a Verace pelo WhatsApp do próprio app.

### O que está incluído

- Cadastro de conta com login por WhatsApp (envio de código por mensagem)
- Tela "Minha Conta" com histórico de pedidos e saldo de cashback
- Sistema completo de cashback (fluxo detalhado abaixo)
- **Aplicação direta do cashback no carrinho do app** — um toque e desconta do total
- Notificações automáticas por WhatsApp: boas-vindas, confirmação de pedido, aviso de cashback creditado, aviso de cashback usado
- Banco de dados próprio para gerenciar saldos e histórico
- Painel de debug básico (apenas para visualização)

### Como o cashback vai funcionar — passo a passo

Como o checkout acontece **dentro do app** (Fase 1), o cashback fica simples: o saldo aparece direto no carrinho e o cliente aplica com um toque, sem cupons nem códigos pra copiar.

**1. Compra**
Cliente compra dentro do app, paga via PIX ou cartão, e o pedido entra na Nuvemshop normalmente.

**2. Crédito automático**
Quando o pagamento é confirmado, o app credita o cashback na conta do cliente (regra ex: 5% sobre o valor pago) e dispara um WhatsApp: *"Você acaba de ganhar R$ 10 de cashback 🎉"*

**3. Visualização**
A qualquer momento, cliente abre o app, vê o saldo acumulado na tela "Meu Cashback" + no canto do carrinho quando está comprando.

**4. Aplicação em 1 toque**
Na próxima compra, no carrinho aparece: *"Você tem R$ 47,30 de cashback — usar agora?"* Cliente toca, o desconto aplica direto no total. Paga só o que sobrou via PIX/cartão dentro do app.

**5. WhatsApp confirma**
Após o pagamento, cliente recebe pelo WhatsApp: *"Pedido confirmado · R$ 47,30 de cashback utilizado"*

**Por que ficou tão simples?** Porque como o checkout é nosso (não da Nuvemshop), não precisamos converter saldo em cupom e fazer o cliente colar código em outro lugar. O app conhece o saldo e aplica direto.

### Esforço estimado: 120–175 horas
### Janela sugerida: 5 a 8 semanas

---

## Fase 3 — Painel de gestão

**Objetivo:** dar autonomia à Verace para gerenciar o programa sem depender do desenvolvedor.

### O que está incluído

- Login admin separado
- Dashboard com métricas: vendas no período, novos clientes, cashback emitido vs resgatado, top produtos
- Lista de clientes com saldo, busca e filtros
- Ficha do cliente: histórico completo + ajuste manual de cashback com motivo
- Configuração das regras de cashback (% por categoria, valor mínimo, validade)
- Envio de mensagens em massa por WhatsApp para públicos segmentados (clientes com saldo, sem compra recente, etc.)
- Logs de auditoria (quem fez o quê)

### Esforço estimado: 85–120 horas
### Janela sugerida: 3 a 5 semanas

---

## Investimento total estimado

| Item | Valor |
|---|---|
| Desenvolvimento (3 fases) | 305–445 horas |
| Setup inicial (domínio, hospedagem, configuração) | R$ 0 |
| Fontes oficiais da marca (opcional) | R$ 0 – 700 |
| **Total de setup** | **R$ 0 – 700** |

**Os valores em reais do desenvolvimento são fechados em conjunto após esta proposta**, por fase, baseado na sua aprovação de cada etapa.

### Custos mensais (a partir da Fase 2, pagos pela Verace diretamente)

| Serviço | Estimativa | Para que serve |
|---|---|---|
| Hospedagem (Vercel) | R$ 0 – 100 / mês | Servir o app |
| Banco de dados | R$ 0 – 150 / mês | Guardar contas, saldos, histórico |
| Provedor de WhatsApp | R$ 200 / mês | Enviar mensagens automáticas |
| **Total estimado** | **R$ 200 – 450 / mês** | A partir da Fase 2 |

Na Fase 1, o app cai dentro dos planos gratuitos e o custo mensal é R$ 0.

---

## Premissas

Para a proposta funcionar nesta faixa de horas e prazos:

1. Verace fornece acesso à API da Nuvemshop (token, criamos juntos se necessário)
2. Verace mantém pelo menos 1 ponto de contato semanal de 15 minutos durante cada fase, para validar entregas
3. As fotos de produto e o logo SVG atuais ficam disponíveis para reuso
4. As contas de hospedagem, banco e WhatsApp são abertas no nome da Verace (você é a dona, eu apenas configuro)
5. O conteúdo de copy (textos do hero, descrições adicionais) é fornecido pela Verace ou já está na loja Nuvemshop
6. Mudanças de escopo durante uma fase em execução são tratadas como pedido adicional, com novo orçamento

---

## Possíveis adicionais (orçados à parte)

- **Manutenção mensal** (correções, ajustes pequenos, monitoramento): valor fixo mensal com 10–15h cobertas
- **Página Viva Prime no novo app** (replicar fluxo de assinatura): 40–60 horas
- **Páginas institucionais** (Sobre, Contato, Onde encontrar): 20–40 horas
- **Push notifications** (avisar promoções no celular do cliente): 12–18 horas
- **Analytics avançado** (Google Analytics 4, Pixel Meta, eventos personalizados): 10–14 horas
- **Reskin/segunda iteração** de design após 6 meses: 30–50 horas

---

## O que NÃO está incluído

Para deixar claro, nenhum dos itens abaixo está nesta proposta:

- App nativo iOS/Android (lojas oficiais)
- Programa de pontos/gamification além do cashback simples
- Programa de indicação/afiliados
- Integração com ERP, contabilidade ou NFe
- Sistema de PDV / caixa de loja física
- Migração da loja Nuvemshop atual (URLs e SEO permanecem intactos)

---

## Próximos passos

1. **Aprovação desta proposta** e definição do valor por fase (em reais)
2. **Kick-off da Fase 1**: alinhamento de detalhes finais e início do desenvolvimento
3. **Primeira versão navegável** em aproximadamente 4 semanas após o kick-off
4. **Entrega final da Fase 1** em 6–7 semanas
5. Decisão conjunta sobre seguir para Fase 2

---

**Vicente Mourão Lima do Amaral**
Desenvolvedor — vicente@... | (telefone)
