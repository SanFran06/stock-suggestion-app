# Como configurar o Codex para o Stock Suggestion App

Pesquisa verificada em 12 de dezembro de 2026.

**Recomendação inicial:** manter o modelo em **Default**, usar velocidade **Standard**, trabalhar no projeto local no Windows e aproveitar o Git e o quadro do GitHub que já estão configurados. Começar sem instalar plugins adicionais. Esta configuração acompanha a arquitetura do [README](README.md).

## Modelo e créditos

| Trabalho | Configuração sugerida |
| --- | --- |
| Implementar uma funcionalidade Java ou Kotlin bem delimitada | **Default + Standard**, com o esforço selecionado pelo cliente. Se precisares de escolher um modelo, a documentação recomenda o **GPT-6.2 Sol** para a maioria das tarefas, quando disponível. |
| Atualizar documentação ou fazer uma alteração pequena e fácil de verificar | Usar esforço **baixo** no Sol ou experimentar **Luna**, se aparecer no seletor. Confirmar a qualidade com uma tarefa pequena antes de adotar o modelo para esse tipo de trabalho. |
| Resolver um erro difícil com Gradle, integração de dados ou build Android | Começar no Sol. Subir o esforço quando a primeira tentativa delimitar o problema e ainda faltar uma explicação. |
| Rever uma mudança que cruza backend, contrato da API e os dois clientes | Começar em **Plan mode** para acertar o âmbito. Considerar **Astra** se a mudança continuar complexa após ser dividida. |

O plano pode incluir uma franquia de uso e permitir créditos adicionais. A escolha do modelo, esforço, contexto, ferramentas e cache afeta o consumo. No GPT-6.2 Sol, a tabela consultada indica que **Fast usa duas vezes** o consumo de Standard, tanto na franquia incluída como nos créditos comprados. A tabela indica uma exceção temporária para o plano Business até 31 de dezembro de 2026. As regras de Ultrafast variam por modelo e plano. Para manter o orçamento em zero, usa o acesso incluído na tua conta e confirma no painel se há créditos comprados ou opções de cobrança adicional ativas. Sessões autenticadas com uma chave da API da OpenAI seguem uma cobrança separada. [Modelos](https://learn.chatgpt.com/docs/models) · [Velocidade](https://learn.chatgpt.com/docs/agent-configuration/speed) · [Preços e limites](https://learn.chatgpt.com/docs/pricing) · [Painel de utilização](https://chatgpt.com/codex/settings/usage)

### Como gastar menos por tarefa

1. **Dá um objetivo e um critério de conclusão.** Por exemplo, «Confirma se o plano gratuito da Alpaca fornece bid, ask, volume e notícias fora da sessão regular. Traz as fontes e separa o que exige teste com uma conta».
2. **Aponta para o contexto certo.** Usa o README, o cartão ou os poucos ficheiros relevantes. Para um erro de build, dá o comando que falhou e a mensagem relevante. Evita colar o repositório inteiro ou logs extensos.
3. **Mantém o mesmo chat durante a mesma tarefa.** Abre outro quando mudares de objetivo, por exemplo, da validação de dados para a interface desktop. O README e o quadro carregam as decisões entre chats.
4. **Usa verificações reproduzíveis.** Quando houver código, pede ao Codex para correr o teste Gradle ou a verificação do módulo afetado e devolver um resumo curto. Usa inspeção visual para problemas de layout e comportamento que o teste automático não cobre.
5. **Mede antes e depois de uma tarefa representativa.** Consulta o painel com outras tarefas paradas e compara o resultado com o esforço usado. Os limites são estimativas de capacidade. Evita planear com um número fixo de créditos por pedido. [Boas práticas](https://learn.chatgpt.com/guides/best-practices) · [Preços e limites](https://learn.chatgpt.com/docs/pricing)

O custo de desenvolver com o Codex e o custo de obter cotações para a app são independentes. As análises diárias estão planeadas para correr no backend Java com regras explícitas. Nenhuma chamada a um modelo da OpenAI faz parte da arquitetura definida. Uma conta de dados de mercado, se for necessária, é independente da conta ChatGPT.

## Plugins e habilidades

| Opção | Recomendação para este projeto |
| --- | --- |
| **Git e GitHub Projects** | Continuar com Git local para código e com o quadro existente para decisões. A pesquisa no catálogo desta sessão encontrou o plugin GitHub indisponível por política do ambiente. O acesso ao quadro pelo navegador já está comprovado. Se o plugin ficar disponível, pode valer a pena para issues, pull requests e CI. Vale confirmar as operações de Projects antes de depender dele para o quadro. |
| **Dados de mercado** | A busca no catálogo não devolveu um conector Alpaca adequado. Para a app, validar a API oficial do fornecedor e integrá-la no backend. A integração do Codex é uma decisão separada. |
| **OpenAI Docs** | Usar a habilidade já disponível para dúvidas sobre o Codex. Um plugin adicional da OpenAI ganha utilidade se o projeto passar a integrar a API da OpenAI. |
| **Visualize e Computer Use** | Usar Visualize para comparar fluxos e explorar ecrãs. Usar Computer Use quando for útil verificar a interface Windows ou trabalhar num quadro do GitHub. Para código e testes, começar pelo Git e terminal. |
| **Skill de validação de fornecedores** | Criar se o trabalho se repetir. A habilidade pode pedir sempre as mesmas verificações de preço, volume, bid/ask, idade da cotação, notícias e limites no pré e pós-mercado. Pode usar exemplos sanitizados para reproduzir falhas sem repetir chamadas externas. |

[Como funcionam skills e plugins](https://learn.chatgpt.com/docs/skills-and-plugins) · [Criar skills](https://learn.chatgpt.com/docs/build-skills) · [Catálogo de plugins](https://chatgpt.com/plugins)

## Configuração do repositório por etapas

1. **Agora:** usar o [README](README.md) como referência de produto e o [quadro](https://github.com/users/SanFran06/projects/1/views/1) para acompanhar estados. Usar Plan mode quando ainda estivermos a tomar decisões de arquitetura.
2. **Quando começar o código:** criar um `AGENTS.md` curto na raiz. Incluir onde vivem o backend Java e o cliente Kotlin, como compilar e testar com os comandos reais do projeto, e a convenção para proteger as chaves do fornecedor de dados. Referenciar o README para as regras do produto.
3. **Quando os comandos estabilizarem:** usar o ambiente local do Codex para atalhos de build e teste, caso sejam úteis. Usar um worktree para uma experiência isolada ou duas mudanças que precisem de avançar em paralelo.
4. **Quando houver trabalho repetitivo:** transformar o procedimento validado numa skill do repositório. Avaliar automações e revisão automática só quando houver frequência que justifique o uso adicional de créditos.

[Instruções com AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [Projetos e chats](https://learn.chatgpt.com/docs/projects)
