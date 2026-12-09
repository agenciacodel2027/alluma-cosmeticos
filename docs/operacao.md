# Operação digital Alluma

## Modelo e papéis

- A Alluma apresenta e vende os produtos no canal digital. Definir com contador e assessoria jurídica as responsabilidades fiscais, consumeristas e contratuais da empresa antes da abertura pública.
- O fornecedor precisa autorizar por escrito a revenda e confirmar saldo, preço, emissão fiscal, separação, acondicionamento, envio ao cliente e processo de devolução.
- O parceiro logístico transporta o pedido e fornece eventos de rastreio conforme o acordo comercial.
- A Pingou Pagamentos é a operadora planejada. Sua integração está pendente; nenhuma venda pode depender de confirmação simulada.
- A equipe Alluma administra catálogo, atendimento, relacionamento, marketing, conciliação e exceções.

## Fluxo normal de um pedido

1. **Aprovar catálogo:** validar marca, autorização de revenda, SKU, variação, fotos comerciais, descrição, preço, margem e saldo consultável.
2. **Receber pedido:** registrar produtos, valores, frete, endereço, consentimentos, origem de campanha e referência do fornecedor.
3. **Validar saldo e preço:** consultar novamente o fornecedor antes de aceitar o pedido; se houver divergência, suspender a cobrança ou avisar o cliente conforme política aprovada.
4. **Confirmar pagamento:** esperar retorno autenticado da Pingou. O navegador não pode marcar um pedido como pago.
5. **Enviar ao fornecedor:** após confirmação válida, criar instrução de separação com SKU, quantidade, destinatário e serviço de entrega acordado.
6. **Confirmar expedição:** receber nota/documento fiscal conforme o modelo definido, transportadora, código de rastreio e data prometida.
7. **Atualizar cliente:** enviar confirmação, despacho, alterações de prazo, entrega e orientações de suporte pelos canais configurados.
8. **Conciliar e fechar:** relacionar pedido, cobrança, liquidação, taxa, custo do fornecedor, frete, repasse, devolução ou estorno.

## Estados sugeridos

- `aguardando_pagamento` → `pagamento_confirmado` → `aguardando_fornecedor` → `em_separacao` → `enviado` → `entregue`.
- Exceções rastreáveis: `pagamento_recusado`, `saldo_indisponivel`, `preco_divergente`, `aguardando_rastreio`, `atrasado`, `cancelado`, `em_devolucao`, `reembolsado`.
- Cada mudança precisa salvar data/hora, origem, responsável e referência do evento, sem permitir pular a confirmação do pagamento.

## Tratamento de exceções

| Caso | Próxima ação |
|---|---|
| Saldo ou preço mudou | Pausar o pedido, registrar resposta do fornecedor e oferecer solução aprovada ao cliente. |
| Pagamento pendente ou duplicado | Não enviar ao fornecedor; reconciliar pelo identificador idempotente da cobrança. |
| Fornecedor não confirmou despacho | Abrir alerta com SLA, avisar cliente quando aplicável e escalar ao parceiro. |
| Atraso, avaria ou extravio | Abrir ocorrência, registrar protocolo, atualizar o cliente e seguir política de solução. |
| Cancelamento/devolução | Confirmar elegibilidade, instruir logística reversa e vincular estorno ao pedido. |

## Marketing dentro da operação

Cada campanha deve ter responsável, objetivo, público, período, orçamento autorizado, canal, criativos aprovados, página de destino, parâmetros UTM, regra de cupom, margem mínima, indicadores e critério de encerramento.

Módulos de marketing previstos no painel:
- Calendário sazonal e lançamento da marca.
- Campanhas e criativos por canal.
- Ofertas, kits e cupons com limite e validade.
- Banners e carrossel da loja.
- Conteúdo social e links rastreáveis.
- E-mail, pós-compra e recuperação de carrinho conforme consentimento.
- Mídia paga com orçamento máximo aprovado e métricas de CPA/ROAS.
- Relatórios de visitas, conversão, ticket, CAC e recompra após instalar analytics.

Não importar listas compradas nem disparar mensagens sem base válida, consentimento e descadastro. Não declarar promoção, desconto, prazo de envio ou estoque sem confirmação comercial.

## Indicadores operacionais

- Catálogo: itens aprovados, disponibilidade atualizada, divergências de preço e margem.
- Pedidos: conversão, pagamento pendente, tempo até confirmação do fornecedor e cancelamentos.
- Entrega: tempo de expedição, prazo cumprido, atraso, avaria e extravio.
- Financeiro: valor bruto, custo do produto, taxas, frete, repasse, estorno e margem líquida.
- Marketing: investimento, origem, CAC, ROAS, vendas atribuídas, consentimentos e descadastros.
- Atendimento: volume, tempo de resposta, solução no primeiro contato e reclamações recorrentes.

## Controles antes da produção

- Contrato e autorização de revenda documentados para cada fornecedor e marca.
- Estoque e preço sincronizados; pedido de teste completo com o parceiro logístico.
- Pingou homologada com webhooks autenticados, idempotência, conciliação, estorno e monitoramento.
- Backend, banco de dados, autenticação do painel, permissões, backups e logs disponíveis.
- Políticas de privacidade, cookies, venda, frete, cancelamento, troca e devolução revisadas e publicadas.
- Testar ruptura de saldo, pagamento recusado, webhook repetido, atraso, devolução e indisponibilidade de parceiro.

A prévia atual no GitHub Pages não cumpre esses controles e serve apenas para revisar identidade visual e navegação demonstrativa.
