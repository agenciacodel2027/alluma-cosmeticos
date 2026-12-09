# Alluma Cosméticos

Loja digital de beleza em construção, com identidade própria e operação sem estoque próprio. O parceiro precisa autorizar a revenda, confirmar disponibilidade, emitir a documentação comercial acordada e despachar ao cliente final. A Pingou Pagamentos será a operadora da Alluma; a integração ainda depende da API e do ambiente seguro da empresa.

## Prévia publicada

- Loja: https://agenciacodel2027.github.io/alluma-cosmeticos/
- Painel: botão Painel operacional no canto inferior da loja.
- Esta versão é uma demonstração estática. Não recebe pagamento, não consulta estoque de fornecedor e não envia pedido a transportadora.
- A simulação do carrinho guarda somente pedidos fictícios no navegador usado na demonstração.

## Módulos planejados

| Área | Responsabilidade |
|---|---|
| Vitrine e conteúdo | Marca, busca, categorias, carrossel sazonal e catálogo autorizado |
| Pedidos | Pagamento, reserva do parceiro, separação, despacho, rastreio e pós-venda |
| Catálogo e saldo | SKU, preço, margem, imagens, variações e sincronização do estoque do parceiro |
| Parceiros e logística | Qualificação, contratos, SLA, cotação, envio direto e logística reversa |
| Pingou Pagamentos | Pix/cartões, webhooks, conciliação, estorno e segurança de credenciais |
| Clientes e atendimento | Consentimentos, solicitações, suporte, trocas, devoluções e reclamações |
| Marketing | Campanhas, calendário, cupons, banners, conteúdo social, e-mail, mídia e métricas |
| Financeiro e relatórios | Repasses, taxas, margem, desempenho comercial e operacional |
| Administração | Equipe, permissões, políticas, integrações, auditoria e segurança |

## Estrutura de produto desejada

index.html é a prévia pública atual. Antes de ativar vendas reais, separar a aplicação em partes testáveis e protegidas:

    apps/
      storefront/       loja, busca, catálogo, sacola e checkout
      backoffice/       painel operacional e marketing
    services/
      orders/           estados do pedido e notificações
      catalog/          catálogo e sincronização do fornecedor
      payments/         adaptador da Pingou e webhooks
      fulfillment/      reserva, despacho e rastreio
      marketing/        cupons, campanhas, consentimentos e métricas
    packages/
      domain/           regras de pedido, preço, margem e status
      ui/               identidade visual e componentes responsivos
      integrations/     contratos de fornecedor, frete, e-mail e analytics
    infra/
      database/         migrações, backups e políticas de acesso
      deploy/           ambientes, domínios e pipeline de publicação
    docs/
      operacao.md       processos, responsabilidades e exceções
      integracoes.md    contratos das APIs e webhooks
      fornecedores.md   critérios de aprovação e SLAs
      marketing.md      calendário, canais, consentimento e indicadores

Essa árvore é o desenho-alvo; as pastas de aplicação ainda não foram implementadas. A versão publicada continua sendo um arquivo estático.

## Regras operacionais essenciais

1. Confirmar disponibilidade e preço no parceiro antes de prometer a venda.
2. Só solicitar separação após pagamento confirmado pela Pingou.
3. Confirmar nota fiscal, responsável por envio, prazo, rastreio e tratamento de devolução no contrato do parceiro.
4. Tratar webhooks de pagamento de forma autenticada e idempotente; segredos ficam no servidor.
5. Separar simulações, homologação e produção; nenhuma campanha ou cobrança deve parecer ativa antes de conexão real.
6. Registrar consentimento de marketing e permitir descadastro.

## Sequência de construção

1. Definir empresa, CNAEs aplicáveis, emissão fiscal, termos da loja e responsabilidades de revenda com contador/assessoria.
2. Aprovar fornecedor e logística com autorização documentada de venda sem estoque, estoque consultável e envio ao consumidor.
3. Receber especificação técnica e credenciais de homologação da Pingou.
4. Escolher banco, autenticação, hospedagem do backend, monitoramento e política de dados.
5. Implementar catálogo/pedido, sincronização de saldo, checkout, webhooks, expedição e painel com usuários e permissões.
6. Homologar cancelamento, ruptura, atraso, estorno, devolução, falha de webhook e conciliação antes da abertura ao público.

## Desenvolvimento

Edite a prévia em index.html. Nunca coloque chaves privadas de pagamento, dados reais de clientes ou credenciais no GitHub Pages. A operação real exige backend autenticado, banco de dados, monitoramento e integrações aprovadas.
