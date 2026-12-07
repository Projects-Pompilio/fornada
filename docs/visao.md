# Fornada: visão do produto

Documento vivo, que nasceu do brainstorm de 06/12/2026. Diz **o que** o Fornada é, **para quem**, **o que entra primeiro** e **por quê**. Decisões importantes ficam na seção [Decisões](#decisões), com data e motivo, para não serem reabertas sem razão. A arquitetura técnica detalhada ganha um documento próprio quando começar o plano de código.

## O que é

Um app para quem faz confeitaria em casa organizar **receitas, ingredientes, compras e estoque** e responder, com um toque no celular:

- quanto custa esta receita?
- tenho o que preciso para fazê-la? quantas vezes dá para fazer?
- o que preciso comprar para a produção do fim de semana?

Endereço: `fornada.pompilio.dev`.

## Para quem

- **Agora:** o dono do projeto, que faz confeitaria por hobby e às vezes vende.
- **Depois:** amigas e amigos que também fazem confeitaria e queiram usar e trocar receitas.
- **Talvez, um dia:** quem vende de verdade (pedidos, precificação). O desenho não fecha essa porta, mas ela não atrasa a primeira entrega.

Uso principal **no celular, na cozinha e no mercado**, como app web instalável (PWA). O computador serve para cadastrar com calma.

## Por que um app e não uma planilha

Uma planilha resolveria boa parte (custo, estoque, quanto dá). O app ganha em três coisas: usar no celular com a mão suja de farinha, dar baixa no estoque com um toque ("fiz essa receita") e montar a lista de compras a partir do que se quer produzir. E confeitaria e programação são hobbies: o projeto é feito sem pressa, com carinho.

## Conceitos

| Conceito | O que é |
|---|---|
| **Ingrediente** | O que se usa nas receitas: "açúcar demerara", "achocolatado", "ovo". É genérico, sem marca. |
| **Unidade base** | Cada ingrediente tem uma só: **g**, **ml** ou **unidade** (ovo). Tudo dele é cadastrado nela. Colher, xícara e pitada ficam para depois. |
| **Compra** | "1 kg de demerara por R$ 5,53 em 06/12". Tem quantidade, preço, data e, opcionalmente, marca, loja e a descrição como veio na nota fiscal. Soma ao estoque e atualiza o custo. |
| **Embalagem** | O tamanho em que o ingrediente costuma ser comprado (1 kg, 395 g, 12 ovos), lembrado das compras. Serve para a lista de compras dizer "1 pacote" em vez de "180 g". |
| **Estoque** | Quanto se tem de cada ingrediente (e de cada sub-receita pronta). Sobe com compras e produções e desce com produções e ajustes. |
| **Custo médio** | O custo por unidade base do que está no estoque, ponderado pelas compras. É o custo usado nas receitas. |
| **Receita** | Ingredientes com quantidades, passo a passo e **rendimento**. |
| **Sub-receita** | Uma receita usada como ingrediente de outra: o brigadeiro de pistache no cookie recheado, o brigadeiro da palha italiana. |
| **Rendimento** | O quanto a receita rende **na unidade base** (o brigadeiro rende 600 g), obrigatório para ela poder ser sub-receita, e **em porções** (24 cookies, 12 fatias), para o custo por porção. |
| **Produção** | O registro de "fiz essa receita ×N": data, receita, multiplicador e o custo daquele momento, congelado. Baixa os ingredientes do estoque e, se for sub-receita, põe o que rendeu no estoque. Forma o histórico. |
| **Ajuste** | Correção manual do estoque ("na verdade tenho 300 g"), para perdas, provas e uso fora das receitas. |
| **Planejamento** | "Sábado: 2× cookie recheado e 1× palha italiana". É a entrada da lista de compras. |
| **Lista de compras** | O que falta para o planejamento, descontado o estoque, arredondado para a embalagem, mais os itens avulsos (papel manteiga, forminhas). |

## Regras de cálculo

São o coração do app. Ficam no código como **regras puras** (sem banco nem rede), com muitos testes.

1. **Custo da receita, em cadeia.** É a soma dos ingredientes diretos (quantidade × custo médio) mais a fração usada de cada sub-receita sobre o custo dela. O cookie que usa 150 g de um brigadeiro que rende 600 g leva 150/600 do custo do brigadeiro, que por sua vez sai dos ingredientes dele.
2. **Sem ciclos.** Uma receita não pode usar, direta ou indiretamente, a si mesma. O cadastro recusa.
3. **Primeiro o que já está pronto.** Para fazer uma receita, usa-se primeiro o estoque de sub-receita (o brigadeiro já feito e congelado). O que faltar desce até a matéria-prima. A mesma regra vale para "quanto dá para fazer" e para a lista de compras.
4. **Quanto dá para fazer.** É o menor valor, entre os ingredientes, de estoque ÷ necessidade, **em vezes inteiras** (2×, nunca 2,4×). O ingrediente que dá esse menor valor é o **limitante** e aparece em destaque. Quando dá 0×, a tela mostra o limitante e quanto falta dele.
5. **Arredondar para a embalagem.** O que falta na lista de compras vira número de embalagens. Sem embalagem conhecida, mostra a quantidade.
6. **Custo da sub-receita produzida.** O que entra no estoque ao produzir uma sub-receita entra com o custo calculado naquele momento.
7. **Histórico congelado.** O custo gravado numa produção não muda quando os preços mudam depois.
8. **Falta de estoque avisa, nunca bloqueia, e o estoque nunca fica negativo.** Quando o "fiz" consome mais do que o estoque registrado, o app avisa ("faltou 250 g de açúcar demerara no estoque") e oferece três saídas:
   - **lançar a compra agora**, já preenchida com o ingrediente (o caso da compra esquecida, que assim deixa a conta certa);
   - **ajustar o estoque** ("na verdade eu tinha X");
   - **seguir assim**: o estoque fica em zero e a produção registra que faltou estoque.

   A parte que faltou entra no custo da produção pelo último custo médio conhecido do ingrediente, para o histórico não ficar com custo zero.

## Primeira versão

Em ordem de entrega, cada uma usável sozinha:

1. **Conta:** entrar com o Google (como no Gibidex). Cada registro tem dono desde o primeiro dia.
2. **Ingredientes e compras:** cadastro com unidade base; compras que somam ao estoque e atualizam o custo médio.
3. **Receitas:** ingredientes e sub-receitas com quantidades, rendimento e passo a passo. A tela da receita mostra o custo em cadeia, o estoque contra a necessidade, quantas dá e o ingrediente limitante.
4. **Produção e ajuste:** o "fiz essa receita ×N", que baixa e repõe o estoque e grava o histórico; e o ajuste manual.
5. **Lista de compras:** planejamento → o que falta → arredondado para a embalagem, com itens avulsos. No mercado, marcar "comprei" e digitar o preço **lança a compra**. A lista pode ser lida sem internet; marcar e lançar o preço precisam de conexão.

## Depois

Sem ordem fixa, para quando a primeira versão estiver em uso, com uma exceção: compartilhar receitas fica para o fim.

- **Outras pessoas usando**, por **convite** (uma lista de e-mails liberados), para controlar custo e uso.
- **Nota fiscal (NFC-e) pelo QR code**, para lançar as compras sozinho. Começa por um **spike** com cupons reais de Pernambuco: o que o portal da SEFAZ-PE devolve? Tem captcha? (Se tiver, não se contorna e o recurso muda de forma.) As descrições da nota ("ACUC DEMERARA UNIAO 1KG") precisam ser associadas ao ingrediente uma vez e lembradas.
- **Venda:** custo por porção já entra na primeira versão; pedidos, clientes, preço sugerido com margem, embalagem e custos indiretos (gás, energia) ficam para depois.
- **Offline completo** (marcar e lançar no mercado sem sinal e sincronizar depois).
- **Medidas caseiras** (colher, xícara) com conversão por ingrediente.
- **Fotos** das receitas.
- **Validade** dos ingredientes e das sub-receitas prontas.
- **Relatórios** do histórico: quanto produzi e quanto gastei por mês.
- **Por último, compartilhar receitas** com amigas: quem recebe ganha uma **cópia**, porque o preço e o estoque são de cada um. O difícil é casar os ingredientes de quem recebe com os de quem enviou; na dúvida, o app pergunta, nunca casa errado em silêncio. Como casar fica para quando chegar a hora.

## Tecnologia

Parte do que funciona no Gibidex e só troca o que fizer sentido, sempre combinado antes:

- TypeScript em monorepo (pnpm + Turborepo); contratos em zod compartilhados; regras puras num pacote próprio.
- Postgres (Neon), Drizzle, PGlite nos testes e no desenvolvimento.
- Next.js com Tailwind e shadcn/ui, TanStack Query, PWA.
- Better Auth com login pelo Google.
- Vitest, Playwright; infraestrutura em Terraform.

**Em aberto, para o plano técnico:**

- **API separada do site, como no Gibidex, ou um app só?** No Gibidex a API existe à parte por causa do futuro app Android, e a separação trouxe custo (repasse com segredo, dois deploys). Aqui é só uma PWA. Uma opção é a API dentro do Next, numa rota que pega tudo, mantendo o contrato e o `createApp`, o que provavelmente pede trocar o Express por algo que rode ali (Hono, por exemplo).
- **Quanto do offline** entra na primeira versão (hoje: só leitura da lista).

## Provedor e custo

- Plano gratuito primeiro (Vercel Hobby, Neon gratuito).
- **O plano Hobby da Vercel é para uso pessoal e não comercial.** Se o Fornada for monetizado, entra o plano pago ou a mudança para outro provedor, mais um motivo para manter as peças portáveis.
- O repositório é **público**: o GitHub Actions não tem limite de minutos, e não precisa de runner próprio.

## Privacidade (LGPD)

- Com outras pessoas usando, entram desde cedo: política de privacidade, excluir a conta e exportar os dados (padrões já feitos no Gibidex).
- Nada de dado pessoal em log.
- **Cupom fiscal costuma ter CPF.** Nenhum cupom real vai para o repositório sem ser anonimizado, nem no spike.
- O repositório é público: segredo nunca entra nele (gitleaks desde o primeiro commit).

## Decisões

| Data | Decisão | Motivo | Alternativas descartadas |
|---|---|---|---|
| 06/12/2026 | Nome **Fornada**, em `fornada.pompilio.dev` | Brasileiro, curto e casa com "fiz uma fornada"; não envelhece se houver venda. Nenhum app com esse nome apareceu nas lojas (INPI não consultado). | Mise, Brigadex, Caderninho, Despensa, Pitada |
| 06/12/2026 | App web instalável (PWA), pensado primeiro para o celular | O uso é na cozinha e no mercado. | App nativo |
| 06/12/2026 | Unidade base fixa por ingrediente (g, ml ou unidade) | Tira a maior parte da complexidade de conversão. | Conversão livre entre medidas desde o início |
| 06/12/2026 | Custo pelo **custo médio ponderado** | Simples e reflete o que se pagou de fato. | Último preço (pode aparecer ao lado); controle compra a compra (preciso demais para o uso) |
| 06/12/2026 | Sub-receitas na primeira versão, com estoque próprio | São o dia a dia: cookie com brigadeiro de pistache, palha italiana. | Deixar para depois (refaria o modelo) |
| 06/12/2026 | Lista de compras na primeira versão | É o que mais vai ser usado. | Deixar para a segunda versão |
| 06/12/2026 | Contas (login pelo Google) desde o início, cada registro com dono | Contas são importantes nos projetos do dono; outras pessoas vão usar depois, e acrescentar dono a todas as tabelas mais tarde é caro. | Uso só local, sem conta |
| 06/12/2026 | Venda preparada, não feita: só rendimento em porções agora | Às vezes há venda; pedidos e precificação não podem atrasar a primeira entrega. | Pedidos e precificação na primeira versão |
| 06/12/2026 | Repositório **público** | Nada secreto no código; Actions sem limite de minutos. | Privado, como o Gibidex |
| 06/12/2026 | Licença **MIT**, por enquanto | Simplicidade; o dono não quer se preocupar com isso agora. Trocar depois só vale para o código novo. | AGPL-3.0 (protegeria a monetização futura) |
| 06/12/2026 | Tecnologia do Gibidex como ponto de partida | Já é conhecida e funciona; trocar só com motivo e combinado. | Começar do zero com outra stack |
| 06/12/2026 | Falta de estoque no "fiz" **avisa e oferece lançar a compra, ajustar ou seguir**; o estoque nunca fica negativo | O estoque pode estar desatualizado e o app não pode atrapalhar na cozinha; estoque negativo não tem significado. Zerar sem perguntar faria a compra lançada depois deixar o estoque maior que o real; o aviso dá um caminho de um toque para lançá-la. | Bloquear o "fiz"; deixar o estoque negativo; zerar em silêncio |
| 06/12/2026 | "Quanto dá para fazer" só em **vezes inteiras** | É o que interessa na cozinha. | Mostrar a fração (2,4×) |
| 06/12/2026 | Outras pessoas entram **por convite** | Controlar custo e uso no começo. | Cadastro aberto a qualquer conta Google |
| 06/12/2026 | Compartilhar receitas é **uma das últimas** coisas | Depende de tudo o mais estar maduro, e o casamento de ingredientes é o trecho mais difícil. | Fazer logo depois da primeira versão |

## Perguntas em aberto

Nenhuma no momento. As do brainstorm foram decididas em 06/12/2026 (ver a tabela acima).
