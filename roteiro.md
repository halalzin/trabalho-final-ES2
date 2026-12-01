# Roteiro de slides — Factory Method

**Entrega:** roteiro de apresentação (sem código).
**Duração:** ~13 minutos de fala (limite 7–20).
**Formato:** o grupo conta a história; o slide só mostra a cena, com no máximo uma palavra.
**Regra que não pode quebrar:** não ler o roteiro. As falas abaixo são a *ideia* de cada bloco —
cada um conta com as próprias palavras, olhando a plateia, não o papel.

> **Assumption:** o padrão escolhido é **Factory Method** (mesmo tema do trabalho). Se o padrão
> do grupo for outro, o esqueleto de 6 momentos e a divisão de tempo continuam valendo — só a
> história muda.

---

## 1. Quadro geral dos slides

| # | Momento | Palavra no slide | Imagem/cena sugerida |
|---|---|---|---|
| 1 | Personagem e cenário | **Cida** | Kombi antiga ao amanhecer, uma mulher de avental ao lado |
| 2 | Personagem e cenário | **Pastel** | Pastel saindo do óleo, vapor |
| 3 | Problema | **Crescer** | Mapa com pinos de novas lojas |
| 4 | Problema | **Bairros** | Três pratos diferentes na mesma mesa |
| 5 | Tentativa ingênua | **Manual** | Caderno gordo demais, páginas voando |
| 6 | Tentativa ingênua | **Tudo** | Uma cozinha só tentando fazer tudo |
| 7 | Tentativa ingênua | **Queimou** | Crepe queimado, tapioca rachada |
| 8 | Tentativa ingênua | **Cansaço** | Mulher sozinha na Kombi fechada, à noite |
| 9 | Virada | **Separar** | Cartão de receita partido em dois |
| 10 | Virada | **Fluxo** | Linha de etapas com um espaço vazio no meio |
| 11 | Virada | **Plug** | Várias kombis, cada uma com seu prato |
| 12 | Revelação | **Factory Method** | Moldura central com módulos encaixando |
| 13 | Moral | **Sim** | Estrada com vários caminhos e um "check" |
| 14 | Moral | **Não** | Caixas demais emaranhadas e um "X" |
| 15 | Créditos | *(livre)* | Nomes + link do repositório |

Regras dos slides, para não perder ponto: **uma palavra**, nada de frase, tópico, legenda, código,
print com texto ou diagrama com nome. O nome do padrão só no slide 12. O slide 15 é a exceção
prevista (créditos).

**Divisão sugerida (5 pessoas):** A narra 1–2 · B narra 3–4 · C narra 5–7 · D narra 8–11 ·
E narra 12–14. Fecha com todos.

---

## 2. Roteiro narrado

### Slide 1 — “Cida”
**Tempo:** 0:00 – 0:50 · **Quem:** A

> Essa é a Dona Cida. Cinquenta e oito anos, mão calejada de quem passou a vida em pé, e uma
> Kombi branca de mil novecentos e setenta e nove que ela chama de segunda casa.
>
> Todo dia, cinco da manhã, ela acende o gás, abre a janelinha lateral e começa a fritar pastel.
> Massa fina, recheio de carne com azeite, borda dobrada com garfo. O ponto é sempre o mesmo.
> Quem passa na praça reconhece o cheiro antes de ver a Kombi.

### Slide 2 — “Pastel”
**Tempo:** 0:50 – 1:30 · **Quem:** A

> E o sonho da Cida é simples: ela não quer depender de estar num lugar só.
>
> Ela quer que o pastel dela chegue a outros bairros, outras cidades. Sem perder a qualidade. E
> sem precisar estar fisicamente em cada fogão. Porque ela só tem duas mãos — e o dia só tem
> vinte e quatro horas.

### Slide 3 — “Crescer”
**Tempo:** 1:30 – 2:10 · **Quem:** B

> Então ela cresce. A primeira filial abre no bairro vizinho, e vende bem. Vende tão bem que a
> segunda abre no centro. E aí começa um detalhe que ninguém previu.

### Slide 4 — “Bairros”
**Tempo:** 2:10 – 3:20 · **Quem:** B

> O centro não quer pastel. O povo do centro quer tapioca.
>
> A terceira loja, perto da faculdade, só sai crepe. A quarta, no bairro novo, só quer pão de
> queijo. Cada lugar tem o seu público, a sua massa, o seu tempo de fogo, o seu equipamento.
>
> E repara numa coisa: o problema cresce **exatamente na proporção do sucesso**. Quanto mais
> lojas, mais pratos, mais variações, mais gente diferente precisando executar do mesmo jeito.
> Aquilo que era “uma receita, uma Kombi” virou uma marca com um cardápio que não para de
> crescer.

### Slide 5 — “Manual”
**Tempo:** 3:20 – 4:20 · **Quem:** C

> E aí a Cida faz o que qualquer um faria. Ela escreve **um manual único** pra todas as lojas.
>
> No começo são quatro páginas. Entra a tapioca, viram doze. Entra o crepe, viram trinta. O
> manual começa a ter instrução do tipo: *se a loja for de pastel, faça assim; se for de tapioca,
> assado; se for de crepe, na chapa; se for de pão de queijo, no forno.* Tudo no mesmo documento.
> Tudo na mesma cozinha de treinamento. Tudo nas costas da mesma pessoa.

### Slide 6 — “Tudo”
**Tempo:** 4:20 – 5:00 · **Quem:** C

> E a consequência é essa cena: uma cozinha só, tentando fazer tudo ao mesmo tempo. Três panelas,
> três tempos, um cozinheiro.
>
> Cada prato novo obriga a reescrever o manual **inteiro** e retreinar **todo mundo** do zero.

### Slide 7 — “Queimou”
**Tempo:** 5:00 – 5:50 · **Quem:** C

> E basta um funcionário confundir a página. O crepe sai frito como pastel. A tapioca racha no
> meio. O cliente vai embora.
>
> E o pior não é o prato perdido. É que o erro de um prato **contamina a reputação dos outros** —
> porque está tudo no mesmo caderno, na mesma cozinha, na mesma cabeça. Um erro no crepe derruba
> a nota do pastel.

### Slide 8 — “Cansaço”
**Tempo:** 5:50 – 6:40 · **Quem:** D

> Uma noite, a Cida senta na escada da Kombi fechada, com a luz de dentro apagada, e entende uma
> coisa que ela vinha evitando.
>
> O problema não é a receita. Ela nunca errou uma receita na vida.
>
> O problema é que ela tentou ensinar **todas as receitas do mesmo jeito, no mesmo lugar, pra
> todo mundo ao mesmo tempo**. Ela passou meses tentando resolver isso escrevendo mais. E mais.
> E mais.

### Slide 9 — “Separar”
**Tempo:** 6:40 – 7:50 · **Quem:** D

> Naquela noite ela separa duas coisas que sempre estiveram grudadas na cabeça dela.
>
> A primeira: **o que é igual em toda loja**. Receber o pedido. Preparar a base. Rechear.
> Cozinhar. Embalar. Entregar. Esse caminho nunca muda — é o que faz o cliente reconhecer a marca
> em qualquer bairro.
>
> A segunda: **o que é diferente em cada loja**. O prato. A massa, o recheio, o tempo, o
> equipamento. E isso não pode ficar dentro do procedimento. Isso pertence à loja, não à marca.

### Slide 10 — “Fluxo”
**Tempo:** 7:50 – 9:00 · **Quem:** D

> Então ela escreve um único caderno de operações. Seis passos fixos.
>
> E no quarto passo — o de fazer o prato — ela deixa **um espaço em branco**. Não escreve
> “pastel”. Não escreve “tapioca”. Escreve: *aqui entra o prato desta loja*.
>
> Presta atenção no que ela fez: o procedimento **não sabe** qual prato vai sair. Ele só sabe que
> vai sair um prato. Quem decide o prato é a loja. O procedimento depende do prato, mas não
> conhece o prato.

### Slide 11 — “Plug”
**Tempo:** 9:00 – 9:50 · **Quem:** D

> Cada loja preenche aquele espaço com a sua receita. A Kombi do pastel preenche com pastel. A do
> centro, com tapioca. A da faculdade, com crepe. A do bairro novo, com pão de queijo.
>
> E o resultado muda tudo: abrir uma loja nova deixa de ser *reescrever o manual* e passa a ser
> *preencher um espaço*. O treinamento vira o mesmo pra todo mundo. O erro de um prato não
> contamina o outro. E a Cida, finalmente, pode dormir.

### Slide 12 — “Factory Method”
**Tempo:** 9:50 – 12:00 · **Quem:** E

> O que a Cida fez, sem saber o nome, é o **Factory Method**. Deixa eu ligar cada peça da
> história com uma peça do padrão.
>
> O **caderno de operações** — o procedimento fixo que todo mundo segue e que em algum ponto
> precisa de um prato — é o **Creator**, a classe criadora. O método que executa o fluxo, tipo
> `prepararPedido()`, é o método de negócio do Creator.
>
> O **espaço em branco no quarto passo** — a decisão “qual prato esta loja faz”, deixada em aberto
> pra cada loja responder — é o **Factory Method** propriamente dito. E presta atenção: ele não
> decide nada. Ele **delega a decisão pra subclasse**.
>
> Cada **loja** — a Kombi do pastel, a do centro, a da faculdade — é um **ConcreteCreator**:
> implementa o espaço em branco devolvendo o seu prato.
>
> O **prato**, tudo que qualquer prato precisa saber fazer — montar, cozinhar, embalar, servir —
> é o **Product**, a interface do produto.
>
> E **pastel, tapioca, crepe e pão de queijo** são os **ConcreteProducts**.
>
> O detalhe que fecha a ideia é esse: o procedimento do caderno nunca menciona “pastel” nem
> “tapioca”. Ele só conhece “prato”. Em software é igual: o código que usa o produto trabalha só
> com a interface, e quem escolhe a implementação concreta é a subclasse criadora.

**Se alguém perguntar “e sem o padrão?”** (resposta curta, já ensaiada):

> Sem o padrão, é o manual antigo: uma classe só, com um `if` gigante por tipo. Cada prato novo
> reabre e reedita o método que já funcionava. Um erro no ramo do crepe pode quebrar o pastel, e
> todo mundo que dependia daquele método precisa ser retestado. Com o padrão, o fluxo nunca é
> tocado: prato novo é classe nova, não edição de classe antiga. É o aberto/fechado na prática.

### Slide 13 — “Sim”
**Tempo:** 12:00 – 13:00 · **Quem:** E

> Onde isso aparece em software de verdade?
>
> Framework de interface: um diálogo desenha botões, mas qual botão — Windows, Material, HTML — é
> decidido pela subclasse. Aplicativo de documento: “novo documento” é um fluxo fixo; o tipo —
> texto, planilha, desenho — é decidido pela subclasse. Meio de pagamento: o checkout é o mesmo,
> cartão, boleto e Pix são pratos diferentes. Driver de banco, parser, conector: o fluxo é fixo,
> o driver concreto varia.
>
> Vale usar quando você **já sabe os passos** do processo, mas o **objeto concreto** que ele usa
> varia — e você quer o processo fechado pra edição e aberto pra extensão.

### Slide 14 — “Não”
**Tempo:** 13:00 – 13:50 · **Quem:** E

> E quando atrapalha?
>
> Quando existe **só um produto** e ele nunca vai variar: aí você ganha uma classe abstrata, duas
> subclasses e um nível de indireção pra criar um objeto só. Quando o time não entende a
> diferença entre procedimento e prato — vira cerimônia. E quando o produto muda de forma o tempo
> todo, a interface vira um balcão de encaixe que não encaixa em nada.
>
> Resumindo: o Factory Method resolve **um** problema — decidir qual objeto criar sem que o código
> que usa o objeto precise saber qual é. Se não é esse o problema, ele só adiciona camada.

### Slide 15 — Créditos
**Tempo:** 13:50 – 14:00

> Obrigado. A história completa, a tabela de ligação com o padrão, os pontos fortes e fracos e as
> fontes estão no README do repositório. Perguntas?

---

## 3. Ensaio: o que cada um precisa saber de cor

Não decorar o texto — decorar **a resposta** para estas perguntas. É o que a banca cobra.

**1. Qual problema o Factory Method resolve?**
> Decide *qual objeto criar* sem que o código que usa o objeto precise conhecer a classe concreta.

**2. Como resolve?**
> O Creator define o fluxo e declara um método abstrato de criação. A subclasse (ConcreteCreator)
> devolve o produto concreto. O fluxo nunca muda.

**3. Quando não usar?**
> Produto único, produto que nunca varia, ou variação que é só configuração.

**4. Diferença para Abstract Factory?**
> Factory Method cria **um** produto por subclasse, via herança. Abstract Factory cria **uma
> família** de produtos, via composição — normalmente usando vários Factory Methods por dentro.

**5. Diferença para Simple Factory?**
> Simple Factory é uma função com `switch`. Resolve a criação, mas você continua editando a mesma
> função a cada produto novo. Não é GoF e viola aberto/fechado.

**6. “Não é só um `new` com outro nome?”**
> É um `new` adiado e polimórfico. Sem o padrão, o cliente faz `new Pastel()`. Com o padrão, o
> cliente chama `criarPrato()` e não conhece a classe concreta.

**7. “Isso não gera classes demais?”**
> Gera, e é o custo real. Compensa quando o eixo de variação é estável e vai crescer. Para um
> produto só, `new` é a resposta certa.

---

## 4. Checklist antes de apresentar

- [ ] Todos os slides com no máximo uma palavra (menos o de créditos).
- [ ] Nome do padrão aparece **só** no slide 12.
- [ ] Nenhum slide com frase, tópico, legenda, código, print com texto ou diagrama nomeado.
- [ ] Ordem dos 6 momentos respeitada: cenário → problema → tentativa → virada → revelação → moral.
- [ ] A história até o slide 11 se sustenta **sem** dizer o nome do padrão.
- [ ] Cronômetro ensaiado entre 12 e 14 minutos.
- [ ] Cada integrante sabe responder as 7 perguntas da seção 3.
- [ ] Slide de créditos com nomes e link do repositório.
- [ ] Ninguém lendo papel na apresentação.
