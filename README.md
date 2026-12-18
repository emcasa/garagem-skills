# Garagem Skills

Skills e integrações MCP do Garagem para consultar imóveis, acompanhar negociações e tarefas e analisar os resultados da imobiliária em assistentes de IA. As orientações cobrem imóveis e CRM, relatórios e configuração da conexão com o Garagem. O pacote disponível neste repositório inclui o plugin para Claude. É necessário ter uma conta no Garagem e acesso à imobiliária que deseja consultar.

## Conectar no Claude

Para usar as ferramentas, abra o [conector Garagem no diretório do Claude](https://claude.ai/directory/garagem). Se você já instalou o plugin deste repositório, também pode abrir a seção de conectores na página dele. O plugin inclui orientações para trabalhar com imóveis, CRM e relatórios.

Conecte o Garagem, entre na sua conta e confira a imobiliária antes de autorizar. A conexão usa OAuth. Não cole senhas, chaves ou códigos de autorização em uma conversa. O acesso respeita suas permissões e os recursos disponíveis na sua conta.

Em uma nova conversa, habilite o Garagem e experimente as seguintes perguntas.

- “Mostre apartamentos à venda em São Paulo por até R$ 800 mil.”
- “Resuma minhas negociações em andamento e os acompanhamentos atrasados.”
- “Compare os leads, CAC e CPL por canal no mês passado.”
- “Mostre a evolução mensal de visitas e leads do site.”
- “Quais corretores acessaram o Garagem hoje?”

Para criar uma tarefa, indique a negociação e a data desejada. O Claude deve confirmar o resultado do Garagem antes de informar que a tarefa foi criada. Relatórios indisponíveis ou sem dados são apresentados como tal.

## Relatórios e limites

O plugin usa o catálogo de fluxos públicos em `https://app.garagem.ai/api/mcp/workflows`, incluindo os vinte relatórios de analytics. Esse endereço mantém o mesmo catálogo para Claude, Claude Code e ferramentas de revisão.

O relatório de interesse em imóveis inclui até os primeiros 50 grupos de cidade/bairro, com indicação de cobertura quando há mais grupos. Os totais do portfólio e a evolução mensal continuam abrangendo o relatório autorizado completo.

As orientações cobrem os vinte relatórios de analytics de aquisição, campanhas, investimento, sites, interesse em imóveis e acessos da equipe, além do resumo operacional. Os fluxos não fazem compras, pagamentos, transferências, envio de mensagens a clientes, alterações de acesso, exclusões ou assinatura de contratos. Outros clientes MCP podem oferecer ferramentas adicionais; as orientações deste plugin mantêm esse limite.

## Atualizações

Este repositório distribui o pacote gerado pelo Garagem. Cada versão passa por revisão em um pull request antes de chegar à branch principal. Para sugerir mudanças, abra uma issue sem incluir dados de clientes ou credenciais.

## Privacidade e suporte

As consultas usam a conexão autenticada com o Garagem. Confira as políticas do Garagem e do Claude antes de compartilhar informações sensíveis. Para remover o acesso, desconecte o Garagem no Claude ou revogue a autorização em Segurança → Aplicações conectadas no Garagem.

- [Garagem e suporte](https://www.garagem.ai/)
- [Privacidade](https://www.garagem.ai/privacidade)
- [Termos de serviço](https://www.garagem.ai/termos)

Licença proprietária; consulte LICENSE.

## Sites no editor e no Studio

A versão 0.2.1 permite consultar sites autorizados, solicitar alterações em rascunho, acompanhar o resultado e publicar após confirmação explícita. Alterar um rascunho não publica o site. Edição com IA e publicação podem consumir recursos da conta; pagamentos continuam fora dos fluxos do plugin.

Os pacotes usam as mesmas definições de ensaio em `skills/garagem/references/site-review-cases.md`. Execute alterações apenas em uma conta de demonstração e com orçamento autorizado. A geração do ZIP não executa esses ensaios nem confirma o deploy das ferramentas no servidor.
