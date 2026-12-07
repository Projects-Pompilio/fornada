# Fornada: visão do produto

Documento vivo, que nasceu do brainstorm de 06/12/2026 e passou por uma revisão independente no mesmo dia. Diz **o que** o Fornada é, **para quem**, **o que entra primeiro** e **por quê**. Decisões importantes ficam na seção [Decisões](#decisões), com data e motivo, para não serem reabertas sem razão. A arquitetura técnica detalhada ganha um documento próprio quando começar o plano de código.

## O que é

Um app para quem faz confeitaria em casa organizar **receitas, ingredientes, compras e estoque** e responder, com um toque no celular:

- quanto custa esta receita?
- tenho o que preciso para fazê-la? quantas vezes dá para fazer?
- o que preciso comprar para a produção do fim de semana?

Endereço: `fornada.pompilio.dev`.

## Para quem

- **Agora:** o dono do projeto, que faz confeitaria por hobby e às vezes vende.
- **Depois:** amigas e amigos que também fazem confeitaria e queiram usar e trocar receitas, sempre por convite.
- **Talvez, um dia:** quem vende de verdade (pedidos, precificação). O desenho não fecha essa porta, mas ela não atrasa a primeira entrega.

Uso principal **no celular, na cozinha e no mercado**, como app web instalável (PWA). O computador serve para cadastrar com calma.

## Por que um app e não uma planilha

Uma planilha resolveria boa parte (custo, estoque, quanto dá). O app ganha em três coisas: usar no celular com a mão suja de farinha, dar baixa no estoque com um toque ("fiz essa receita") e montar a lista de compras a partir do que se quer produzir. E confeitaria e programação são hobbies: o projeto é feito sem pressa, com carinho.

## Conceitos

| Conceito | O que é |
|---|---|
| **Ingrediente** | O que se usa nas receitas: "açúcar demerara", "achocolatado", "ovo". É genérico, sem marca. Quando a marca muda a receita ou muda muito o preço (chocolate nobre contra chocolate comum), são **ingredientes diferentes**, senão o custo médio mistura produtos que não se substituem. |
| **Unidade base** | Cada ingrediente tem uma só: **g**, **ml** ou **unidade** (ovo). Tudo dele é cadastrado nela. Colher, xícara e pitada ficam para depois. |
| **Compra** | "2 × 395 g de leite condensado por R$ 13,80 em 06/12". Guarda o **número de embalagens**, o **tamanho da embalagem** (opcional: a granel não tem) e o **preço total**, com data e, opcionalmente, marca, loja e a descrição como veio na nota fiscal. Gera um movimento de entrada no estoque. |
| **Embalagem** | O tamanho em que o ingrediente costuma ser comprado (1 kg, 395 g, 12 ovos). A sugerida é a da **última compra**, e pode ser trocada. Serve para a lista de compras dizer "1 pacote de 1 kg" em vez de "180 g". |
| **Movimento de estoque** | Cada entrada ou saída, com quantidade e valor: compra, consumo de uma produção, entrada de uma produção, ajuste e estorno. É a **fonte da verdade**: o estoque e o custo médio são calculados a partir dos movimentos, nunca guardados soltos. |
| **Estoque** | Quanto se tem de cada ingrediente e de cada sub-receita pronta. É a soma dos movimentos e **nunca fica negativo** (regra 9). |
| **Custo médio** | O custo por unidade base do que está no estoque, ponderado pelas entradas. Para não perder precisão (R$ 5,53/kg dá R$ 0,00553/g), guarda-se o **valor total e a quantidade**, não o custo unitário arredondado. Com o estoque zerado, vale o **último custo médio conhecido**. Sub-receitas prontas têm custo médio próprio, pela mesma regra. |
| **Receita** | Ingredientes e sub-receitas com quantidades, passo a passo e rendimento. Cada linha guarda **valor e unidade** ("250 g"), aceitando por enquanto só a unidade base do ingrediente, para que as medidas caseiras entrem depois sem mudar o que já existe. |
| **Sub-receita** | Uma receita usada como ingrediente de outra: o brigadeiro de pistache no cookie recheado, o brigadeiro da palha italiana. |
| **Rendimento** | O que a receita rende. Toda receita tem uma **unidade base própria** (g, ml ou unidade) e um **rendimento esperado** nela (o brigadeiro rende 600 g), obrigatório para ela poder ser sub-receita. Opcionalmente, rende também em **porções** (24 cookies, 12 fatias), para o custo por porção; sem porções, mostra-se só o custo total. Na produção vale o **rendimento real** (regra 6). |
| **Custo estimado** | Quanto a receita custaria se feita hoje: em cadeia, a preços atuais (custo médio de cada ingrediente), **sem** olhar o estoque de sub-receita pronta. É o custo da tela da receita. |
| **Custo realizado** | Quanto uma produção custou de fato: o que saiu do estoque, pelo custo médio de cada item, inclusive a sub-receita pronta feita semanas antes. É o custo do histórico. |
| **Produção** | O registro de "fiz essa receita ×N": data, receita, multiplicador, rendimento real (se for sub-receita) e **as linhas consumidas** (item, quantidade e custo unitário), não só o total. Gera os movimentos de consumo e, se for sub-receita, a entrada do que rendeu. Forma o histórico. Pode ser **desfeita**, por estorno. |
| **Ajuste** | Correção manual do estoque ("na verdade tenho 300 g"), para o estoque inicial, perdas, provas e uso fora das receitas. |
| **Planejamento** | "Sábado: 2× cookie recheado e 1× palha italiana". Há **um planejamento ativo** por vez. É a entrada da lista de compras. |
| **Lista de compras** | O que falta para o planejamento, descontado o estoque, arredondado para a embalagem, mais os itens avulsos (papel manteiga, forminhas). É **calculada ao vivo**, não é uma foto. |

## Regras de cálculo

São o coração do app. Ficam no código como **regras puras** (sem banco nem rede), com muitos testes.

1. **Custo estimado, em cadeia.** É a soma dos ingredientes diretos (quantidade × custo médio) mais a fração usada de cada sub-receita sobre o custo estimado dela. O cookie que usa 150 g de um brigadeiro que rende 600 g leva 150/600 do custo do brigadeiro, que por sua vez sai dos ingredientes dele. Se algum ingrediente da cadeia nunca teve custo, a tela mostra **"custo incompleto"** e diz qual falta, nunca um total silenciosamente menor.
2. **Sem ciclos.** Uma receita não pode usar, direta ou indiretamente, a si mesma. O cadastro recusa.
3. **Primeiro o que já está pronto, depois proporcional.** Para calcular o que uma receita precisa, usa-se primeiro o estoque de sub-receita pronta (o brigadeiro feito e congelado). O que faltar dela desce até a matéria-prima **proporcionalmente** (150 g de um brigadeiro de 600 g = 1/4 dos ingredientes do brigadeiro), com o aviso "equivale a 0,25 receita de brigadeiro". A mesma regra vale para "quanto dá para fazer" e para a lista de compras; na lista, o arredondamento para a embalagem já faz comprar a lata inteira.
4. **Quanto dá para fazer.** É o **maior número inteiro de vezes** (2×, nunca 2,4×) cuja necessidade, calculada pela regra 3, cabe no estoque. Não é uma simples divisão, porque o mesmo ingrediente pode aparecer em vários níveis (manteiga no cookie e no brigadeiro) e a necessidade muda quando o pronto acaba. O **limitante** é o que falta primeiro na vez seguinte e aparece em destaque. Quando dá 0×, a tela lista **tudo o que falta** e quanto.
5. **Lista de compras.** Soma as necessidades de todo o planejamento, desconta o estoque **uma vez só** e arredonda o que falta para a embalagem, mostrando a falta real ("1 pacote de 1 kg — faltam 5 g"); sem embalagem conhecida, mostra a quantidade. Como é calculada ao vivo, o item some quando a compra entra no estoque. O "fiz" de uma receita planejada **marca o item do planejamento como feito**, para a lista não pedir tudo de novo.
6. **Sub-receita feita na hora e rendimento real.** Se o "fiz" precisa de sub-receita que não há pronta, o app pergunta se ela foi feita agora e quantas vezes. Se sim, registra a **produção inteira da sub-receita** (a sobra vai para o estoque) e depois consome dela. Em toda produção de sub-receita, o rendimento vem preenchido com o esperado e **pode ser editado** ("rendeu 540 g"). O custo do lote é dividido pelo rendimento real.
7. **Custo médio pelos movimentos.** O custo médio segue a **ordem de lançamento**; a data da compra é informativa. A entrada de uma sub-receita produzida usa o custo realizado do lote.
8. **Histórico congelado, correções por estorno.** O custo gravado numa produção não muda quando os preços mudam depois. Corrigir uma compra (o R$ 55,30 que era R$ 5,53) corrige o estoque daí em diante, **mas não reescreve produções já gravadas**, e a tela da correção diz isso. Desfazer uma produção ou uma compra é um movimento de **estorno**, nunca apagar. Ingredientes e receitas com histórico são **arquivados**, não apagados.
9. **Falta de estoque avisa, nunca bloqueia, e o estoque nunca fica negativo.** Quando o "fiz" consome mais do que o estoque registrado, o app avisa ("faltou 250 g de açúcar demerara no estoque") e oferece três saídas:
   - **lançar a compra agora**, já preenchida com o ingrediente (o caso da compra esquecida, que assim deixa a conta certa);
   - **ajustar o estoque** ("na verdade eu tinha X");
   - **seguir assim**: o estoque fica em zero e a produção registra que faltou estoque.

   A parte que faltou entra no custo realizado pelo último custo médio conhecido do ingrediente, para o histórico não ficar com custo zero.
10. **Ajuste para cima tem custo.** O que entra por ajuste ("tinha 100 g, na verdade tenho 300 g") entra pelo custo médio atual do ingrediente. Se ele nunca teve custo (o estoque inicial de algo que nunca foi comprado pelo app), o app pede o custo; se ficar sem, o ingrediente segue como "custo incompleto" (regra 1).

## Primeira versão

Em ordem de entrega, cada uma usável sozinha:

1. **Conta e convite:** entrar com o Google (como no Gibidex), só para e-mails convidados. A lista de convites fica **no banco** e começa só com o e-mail do dono. Cada registro tem dono desde o primeiro dia.
2. **Ingredientes, compras e ajuste:** cadastro com unidade base; compras com embalagens e preço total; ajuste manual, que já serve para lançar o **estoque inicial** do que há em casa. O estoque e o custo médio saem dos movimentos.
3. **Receitas:** ingredientes e sub-receitas com quantidades, rendimento e passo a passo. A tela da receita mostra o custo estimado (ou "custo incompleto"), o estoque contra a necessidade, quantas dá e o limitante.
4. **Produção:** o "fiz essa receita ×N", com sub-receita feita na hora, rendimento real, aviso de falta de estoque, custo realizado, histórico e desfazer.
5. **Lista de compras:** um planejamento ativo → o que falta → arredondado para a embalagem, com itens avulsos (só para marcar, sem preço). No mercado, marcar "comprei" lança a compra, deixando trocar a quantidade e o tamanho da embalagem. Precisa de internet.

## Limitações conhecidas

Aceitas de propósito na primeira versão:

- **Gema e clara:** a receita que pede "3 gemas" usa o ingrediente "ovo" (3 unidades) e as claras não voltam ao estoque.
- **Medidas caseiras** (colher, xícara) e conversão entre unidades ("100 g de ovo") não existem ainda; a linha da receita já guarda a unidade para isso entrar depois.
- **Estoque compartilhado** entre pessoas da mesma casa está fora do escopo: o dono de cada registro é a pessoa, não a cozinha.
- **Sem internet**, o app não funciona.

## Depois

Sem ordem fixa, para quando a primeira versão estiver em uso, com uma exceção: compartilhar receitas fica para o fim.

- **Offline**, como uma entrega própria: ler a lista e marcar e lançar no mercado sem sinal, sincronizando depois, com cuidado com os dados da conta guardados no aparelho (inclusive depois de sair da conta).
- **Outras pessoas usando**, por convite (a lista de e-mails liberados já existe desde a primeira versão).
- **Nota fiscal (NFC-e) pelo QR code**, para lançar as compras sozinho. Começa por um **spike** com cupons reais de Pernambuco: o que o portal da SEFAZ-PE devolve? Tem captcha? (Se tiver, não se contorna e o recurso muda de forma.) As descrições da nota ("ACUC DEMERARA UNIAO 1KG") precisam ser associadas ao ingrediente uma vez e lembradas.
- **Venda:** o custo por porção já entra na primeira versão; pedidos, clientes, preço sugerido com margem, embalagem e custos indiretos (gás, energia) ficam para depois. Os itens avulsos com preço entram junto com os custos indiretos.
- **Medidas caseiras** (colher, xícara) e fator de conversão por ingrediente (1 ovo ≈ 50 g).
- **Fotos** das receitas.
- **Validade** dos ingredientes e das sub-receitas prontas.
- **Relatórios** do histórico: quanto produzi e quanto gastei por mês.
- **Por último, compartilhar receitas** com amigas: quem recebe ganha uma **cópia**, porque o preço e o estoque são de cada um. O difícil é casar os ingredientes de quem recebe com os de quem enviou; na dúvida, o app pergunta, nunca casa errado em silêncio. Como casar fica para quando chegar a hora.

## Tecnologia

Parte do que funciona no Gibidex e só troca o que fizer sentido, sempre combinado antes:

- TypeScript em monorepo (pnpm + Turborepo); contratos em zod compartilhados; regras puras num pacote próprio.
- Postgres (Neon), Drizzle, PGlite nos testes e no desenvolvimento.
- Next.js com Tailwind e shadcn/ui, TanStack Query, PWA instalável (sem offline na primeira versão).
- Better Auth com login pelo Google.
- Vitest, Playwright; infraestrutura em Terraform.

## Provedor e custo

- Plano gratuito primeiro (Vercel Hobby, Neon gratuito).
- **O plano Hobby da Vercel é para uso pessoal e não comercial.** Se o Fornada for monetizado, entra o plano pago ou a mudança para outro provedor, mais um motivo para manter as peças portáveis.
- O repositório é **público**: o GitHub Actions não tem limite de minutos, e não precisa de runner próprio.

## Privacidade (LGPD)

- **Do login pelo Google, guarda-se só o nome e o e-mail** (a foto não), para identificar a conta.
- Com outras pessoas usando, entram: política de privacidade, excluir a conta e exportar os dados (padrões já feitos no Gibidex). A política declara a **região do banco**; se ele ficar fora do Brasil, há transferência internacional a declarar.
- Nada de dado pessoal em log.
- **E-mails de convite são dado pessoal:** ficam no banco, nunca no repositório, no Terraform ou em logs da CI (o repositório e os logs são públicos).
- **Cupom fiscal costuma ter CPF**, e a chave e a URL do QR code identificam a compra e quem vendeu. Nenhum cupom real vai para o repositório sem ser anonimizado, nem no spike; a chave da nota não vai para log nem para URL do próprio app.
- O repositório é público: segredo nunca entra nele (gitleaks desde o primeiro commit).

## Decisões

| Data | Decisão | Motivo | Alternativas descartadas |
|---|---|---|---|
| 06/12/2026 | Nome **Fornada**, em `fornada.pompilio.dev` | Brasileiro, curto e casa com "fiz uma fornada"; não envelhece se houver venda. Nenhum app com esse nome apareceu nas lojas (INPI não consultado). | Mise, Brigadex, Caderninho, Despensa, Pitada |
| 06/12/2026 | App web instalável (PWA), pensado primeiro para o celular | O uso é na cozinha e no mercado. | App nativo |
| 06/12/2026 | Unidade base fixa por ingrediente (g, ml ou unidade); a linha da receita guarda valor e unidade | Tira a maior parte da complexidade de conversão, sem impedir as medidas caseiras depois. | Conversão livre entre medidas desde o início |
| 06/12/2026 | Custo pelo **custo médio ponderado**, seguindo a ordem de lançamento | Simples e reflete o que se pagou de fato. | Último preço; controle compra a compra; recalcular tudo pela data da compra (quebraria o histórico congelado) |
| 06/12/2026 | **Movimentos de estoque** como fonte da verdade; desfazer por estorno; arquivar em vez de apagar | Corrigir, desfazer e lançar com atraso precisam de regra, e o histórico precisa saber o que foi consumido. É caro de mudar depois. | Guardar só o saldo e o custo atual |
| 06/12/2026 | Dois custos: **estimado** (tela da receita) e **realizado** (produção) | A sub-receita pronta foi feita com os preços de outro dia; um custo só confundiria. | Um custo só |
| 06/12/2026 | Sub-receitas na primeira versão, com estoque e custo médio próprios | São o dia a dia: cookie com brigadeiro de pistache, palha italiana. | Deixar para depois (refaria o modelo) |
| 06/12/2026 | Sub-receita que falta conta **proporcionalmente** no "quanto dá" e na lista; no "fiz", o app pergunta se ela foi feita na hora e registra a produção inteira | Na cozinha se faz a receita inteira e sobra; a lista já arredonda para a embalagem. | Sempre receitas inteiras de sub-receita nos cálculos (compra a mais e complica a conta) |
| 06/12/2026 | Rendimento esperado editável na produção (rendimento real) | O ponto do brigadeiro varia; o estoque e o custo do lote precisam do real. | Corrigir depois por ajuste |
| 06/12/2026 | Lista de compras na primeira versão, calculada ao vivo, com um planejamento ativo | É o que mais vai ser usado. | Deixar para a segunda versão; lista como foto |
| 06/12/2026 | **Sem offline na primeira versão**; o offline vira uma entrega própria depois | Guardar dados da conta no aparelho exige cuidados (inclusive depois de sair da conta) para um ganho parcial, já que marcar e lançar o preço continuariam pedindo internet. | Só ler a lista sem internet na primeira versão |
| 06/12/2026 | Contas (login pelo Google) desde o início, cada registro com dono | Contas são importantes nos projetos do dono; outras pessoas vão usar depois, e acrescentar dono a todas as tabelas mais tarde é caro. | Uso só local, sem conta |
| 06/12/2026 | **O dono do registro é a pessoa**; estoque compartilhado da mesma casa fica fora do escopo | Não há esse caso à vista, e abstração sem uso é peso. | Dono = "cozinha" com membros (uma tabela a mais agora) |
| 06/12/2026 | **Convite desde a primeira versão**, com a lista no banco | O login pelo Google num endereço público deixaria qualquer pessoa entrar; controla custo e uso. Banco, e não Terraform, porque o repositório e os logs da CI são públicos. | Cadastro aberto; convite só quando outras pessoas usarem |
| 06/12/2026 | Ajuste de estoque já na entrega 2 | O estoque inicial (o que já há em casa) precisa entrar sem inventar compras. | Ajuste só junto com a produção |
| 06/12/2026 | Venda preparada, não feita: só rendimento em porções agora | Às vezes há venda; pedidos e precificação não podem atrasar a primeira entrega. | Pedidos e precificação na primeira versão |
| 06/12/2026 | Falta de estoque no "fiz" **avisa e oferece lançar a compra, ajustar ou seguir**; o estoque nunca fica negativo | O estoque pode estar desatualizado e o app não pode atrapalhar na cozinha; estoque negativo não tem significado. Zerar sem perguntar faria a compra lançada depois deixar o estoque maior que o real; o aviso dá um caminho de um toque para lançá-la. | Bloquear o "fiz"; deixar o estoque negativo; zerar em silêncio |
| 06/12/2026 | "Quanto dá para fazer" só em **vezes inteiras** | É o que interessa na cozinha. | Mostrar a fração (2,4×) |
| 06/12/2026 | Compartilhar receitas é **uma das últimas** coisas | Depende de tudo o mais estar maduro, e o casamento de ingredientes é o trecho mais difícil. | Fazer logo depois da primeira versão |
| 06/12/2026 | Repositório **público** | Nada secreto no código; Actions sem limite de minutos. | Privado, como o Gibidex |
| 06/12/2026 | Licença **MIT**, por enquanto | Simplicidade; o dono não quer se preocupar com isso agora. Trocar depois só vale para o código novo. | AGPL-3.0 (protegeria a monetização futura) |
| 06/12/2026 | Tecnologia do Gibidex como ponto de partida | Já é conhecida e funciona; trocar só com motivo e combinado. | Começar do zero com outra stack |

## Perguntas em aberto

- **API separada do site, como no Gibidex, ou um app só?** No Gibidex a API existe à parte por causa do futuro app Android, e a separação trouxe custo (repasse com segredo, dois deploys). Aqui é só uma PWA. Uma opção é a API dentro do Next, numa rota que pega tudo, mantendo o contrato e o `createApp`, o que provavelmente pede trocar o Express por algo que rode ali (Hono, por exemplo). Decide-se no plano técnico.
