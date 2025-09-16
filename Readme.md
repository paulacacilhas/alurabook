***Parte 1***
- DevTools:
    Utilizamos o DevTools do navegador para simular a visualização do site em diferentes dispositivos, como o iPhone 12 Pro.
    Essa ferramenta permite ajustar o tamanho da tela e inspecionar elementos HTML e estilos CSS.
- Reset.css:
    Implementamos o arquivo reset.css para remover os estilos padrões dos navegadores e evitar discrepâncias na exibição do site.
    Copiamos o código do reset.css do Meyerweb e o importamos no arquivo index.html.
**Analogia**
Imagine que você está montando um palco para um show.
- DevTools como um camarim: O DevTools é como um camarim completo para o seu palco (site). Ele permite que você veja como o palco se comporta em diferentes tamanhos de tela (celulares, tablets, computadores), assim como um camarim permite que os artistas experimentem diferentes roupas e maquiagens antes de entrar no palco.
- Reset.css como uma faxina: Sabe quando você precisa limpar o palco antes de montar tudo? O reset.css serve para isso. Cada navegador (Chrome, Firefox, Safari) tem suas próprias configurações padrão para o palco, como cores e espaços. O reset.css remove todas essas configurações padrão, deixando o palco limpo para que você possa construir o seu show do jeito que quiser, sem surpresas.

***Parte 2***
- Use seletores de elemento (como body) para aplicar estilos diretamente a elementos HTML.
- Use seletores de classe (como .nome-da-classe) para aplicar estilos a elementos que possuem uma classe específica.
- Principais pontos abordados:
1. Download de Imagens do Figma:
    Aprendemos a exportar os ícones e o logo do AluraBooks a partir do layout no Figma, ajustando o formato para SVG quando necessário.
2. Estrutura HTML do Header:
    Utilizamos a tag <header> para definir o cabeçalho da página.
    Adicionamos um <span> para o ícone do menu hambúrguer, que será estilizado com CSS para exibir a imagem de fundo.
    Inserimos a imagem do logo e os ícones de favoritos, compras e perfil dentro de tags <a> (âncora) para criar links.
    Utilizamos o atributo alt em todas as imagens para garantir a acessibilidade.
3. Estilização CSS com Flexbox:
    Criamos um arquivo header.css para os estilos específicos do cabeçalho.
    Importamos o arquivo header.css no styles.css utilizando a regra @import url().
    Utilizamos o Flexbox para posicionar os elementos do cabeçalho de forma responsiva.
    Dividimos o cabeçalho em dois containers: um para o menu hambúrguer e o logo, e outro para os ícones da direita.
    Aplicamos <display: flex>, <justify-content: space-between> e <align-items: center> ao cabeçalho para distribuir os elementos horizontalmente e centralizá-los verticalmente.
    Aplicamos <display: flex> e <align-items: center> aos containers para centralizar os elementos dentro deles.
    Adicionamos a classe container__imagem a todas as imagens e aplicamos padding: 1em para criar um espaçamento entre elas.
    Configuramos a imagem de fundo do menu hambúrguer com background-repeat: no-repeat e background-position: center para evitar repetições e centralizá-la.
**Resumo**: aprendemos a estruturar o HTML do cabeçalho, baixar imagens do Figma e utilizar o Flexbox para criar um layout responsivo e alinhado.
- Nesta aula, aprendemos a criar a interação do menu hambúrguer utilizando apenas HTML e CSS, sem a necessidade de JavaScript.
    Primeiro, adicionamos um input type="checkbox" e uma label associada para detectar o clique no ícone do menu. Em seguida, criamos uma lista de categorias (ul e li) que será exibida quando o menu for clicado.
    Para controlar a exibição da lista, utilizamos a propriedade display: none para ocultá-la inicialmente e, com a pseudoclasse :checked e o combinador ~, exibimos a lista quando o checkbox é marcado.
    Por fim, ajustamos o posicionamento da lista utilizando position: relative no cabeçalho e position: absolute na lista, garantindo que ela apareça abaixo do menu hambúrguer.
**Analogia**
    Imagine que o menu hambúrguer é como uma porta secreta em um castelo (o cabeçalho). Normalmente, essa porta está escondida (display: none), mas quando um visitante (o usuário) clica em um botão especial (o ícone do menu hambúrguer), a porta se abre (display: block) e revela uma lista de salas (as categorias do menu).
    O input type="checkbox" é como uma chave que destrava essa porta secreta. Quando a chave está na posição "destravada" (marcada), a porta se abre. O label for="menu" é como a fechadura que conecta a chave à porta.
    A lista de categorias (ul class="lista-menu") é como um mapa que mostra todas as salas disponíveis no castelo. Cada sala (categoria) é listada individualmente (li), e o título "Categorias" é como a placa que indica o que o mapa representa.
    O position: relative no cabeçalho é como dizer que o castelo tem uma localização fixa no mundo. Já o position: absolute na lista de categorias é como dizer que o mapa pode ser colocado em qualquer lugar dentro do castelo, dependendo de onde queremos que ele apareça.
    Ao usar top: 100%, estamos dizendo para o mapa ficar posicionado exatamente abaixo do castelo, ocupando todo o espaço vertical disponível.
- Olá! Nesta aula, customizamos o menu hambúrguer, focando na aparência da lista que se abre ao clicar no ícone.
    1. Primeiro, aplicamos um padding e background-color branco aos itens da lista (.lista-menu__titulo e .lista-menu__item) para espaçamento e cor de fundo.
    2. Em seguida, alteramos a cor do título "Categorias" para laranja, criando uma variável --laranja no styles.css e aplicando-a com color: var(--laranja) no header.css.
    3. Depois, modificamos a cor dos elementos da lista para um gradiente azul, copiando os valores do Figma, criando a variável --azul-degrade e utilizando background, -webkit-background-clip, -webkit-text-fill-color e background-clip para aplicar o gradiente ao texto.
    4. Ajustamos as propriedades da fonte, transformando o texto para maiúsculas com text-transform: uppercase.
    5. Por fim, ampliamos o espaço da lista na tela, definindo width: 60vw para ocupar 60% da largura da viewport.
- Nesta aula, construímos o banner de um site, que inclui um título, um parágrafo e um campo de busca.  
    1. Estrutura HTML:
        Utilizamos uma <section> com a classe "banner" para englobar o conteúdo do banner.
        Adicionamos um <h2> com a classe "banner__titulo" para o título "Já sabe por onde começar?".
        Inserimos um <p> com a classe "banner__texto" para o texto descritivo.
        Criamos um <input type="search" com a classe "banner__pesquisa" para a barra de busca, utilizando o atributo placeholder para adicionar o texto "Qual será sua próxima leitura?".
    2. Estilização CSS:
        Importamos o arquivo banner.css no styles.css para organizar os estilos.
        Na classe .banner, definimos a cor de fundo com um gradiente linear (background: var(--azul-degrade);), a cor do texto como branco (color: var(--branco);) e centralizamos o conteúdo (text-align: center;).
        Na classe .banner__titulo, ajustamos o tamanho da fonte para 18px e o peso para 700 (font-size: 18px; font-weight: 700;).
        Na classe .banner__texto, alteramos o peso da fonte para 500 (font-weight: 500;) e adicionamos margem superior e inferior de 1em (margin: 1em 0;) para espaçamento.
        Adicionamos um padding de 2.5em 2em na classe banner para criar um espaçamento interno ao redor do conteúdo.
- Nesta aula, focamos na estilização da barra de pesquisa (input type search) no banner do site, utilizando CSS.
    1. Primeiro, alteramos a aparência da barra, tornando o fundo transparente, adicionando uma borda branca arredondada e definindo a cor do texto como branco. Em seguida, ajustamos o espaçamento interno e a largura da barra para ocupar todo o espaço disponível no banner.
    2. Por fim, personalizamos o placeholder, adicionando a lupa como imagem de fundo e centralizando o texto. A lupa desaparece quando o usuário começa a digitar na barra de pesquisa, proporcionando uma experiência de busca limpa e intuitiva.
***Parte 3***
- Nesta aula, aprendemos a integrar um carrossel de imagens utilizando o SwiperJS em um projeto HTML e CSS.
    1. Primeiro, criamos o título "Novos lançamentos" e o estilizamos. Em seguida, importamos o SwiperJS a partir de um CDN (Content Delivery Network) e adicionamos o HTML necessário para o carrossel.
    2. Baixamos as imagens dos livros que seriam exibidos no carrossel e as adicionamos ao HTML.
    3. Para fazer o carrossel funcionar, inicializamos o SwiperJS com JavaScript, definindo opções como o espaço entre os slides e o número de slides por visualização.
    4. Estilizamos as imagens do carrossel para que se encaixassem corretamente no layout e removemos as setas de navegação padrão do SwiperJS.
    5. Por fim, adicionamos a paginação (os indicadores de página) ao carrossel e a estilizamos para que se integrasse visualmente ao projeto. Também removemos a barra de rolagem padrão do SwiperJS.
- Nesta aula, construímos um card (cartão) para sugerir outras leituras de interesse, utilizando HTML e CSS.
    1. Primeiro, analisamos a estrutura do card no Figma, identificando os elementos que o compõem: textos, imagem do Angular, ícones de coração e sacola, e um botão "Saiba mais".
    2. Em seguida, criamos a estrutura HTML do card, utilizando divs para organizar os elementos em linhas e colunas com o auxílio do Flexbox. Adicionamos os títulos, a descrição do livro e a imagem do Angular.
    3. Na sequência, inserimos os ícones de coração e sacola, e o botão "Saiba Mais", utilizando uma lista não ordenada (ul) para os ícones e uma tag <a> (âncora) para o botão.
    4. Por fim, customizamos o card com CSS, definindo cores, fontes, espaçamentos e estilos para os elementos, utilizando as variáveis de cores já definidas no projeto.
- Nesta aula, o foco foi a criação da seção de "Tópicos Visitados Recentemente" em HTML e CSS.
    1. Primeiro, foi construída a estrutura HTML com uma section, um título (h2) e uma lista (ul) de tópicos, onde cada tópico é um link (a).
    2. Em seguida, a estilização foi feita em um arquivo CSS separado (topicos.css), importado no arquivo principal (styles.css). A estilização incluiu:
        . Um fundo com gradiente azul.
        . Alinhamento centralizado do texto.
        . Cor branca para o título.
        . Formatação da lista para quebrar em várias linhas e centralizar os itens.
        . Estilização dos links com cor branca, fundo laranja, remoção do sublinhado e ajuste de tamanho e peso da fonte.
        . Além disso, foram ajustadas as margens e paddings para melhorar o espaçamento e a aparência geral da seção.
- Nesta aula, finalizamos o layout mobile do projeto, criando a seção de contato e o rodapé.
    1. Seção de Contato:
        . Adicionamos um título "Fique por dentro das novidades!", um parágrafo de texto explicativo e um campo de e-mail para cadastro.
        . Estilizamos o título com um gradiente azul, ajustamos o tamanho e peso da fonte.
        . Estilizamos o campo de e-mail, adicionando borda arredondada, ícone de e-mail e ajustando o espaçamento do texto.
    2. Rodapé:
        . Adicionamos uma linha horizontal (<hr />) para separar o conteúdo do rodapé.
        . Criamos um rodapé com o texto "Grupo Alura" e o estilizamos com um fundo branco e padding.

***Parte 4***
- Nesta aula, aprendemos a transformar o layout para dispositivos móveis, adicionando o título "Alura Books" ao lado do logo no header. Foi  necessário importar a fonte "Josephine Sans" do Google Fonts e aplicá-la com diferentes pesos (400 e 700) para as partes normal e em negrito do título.
    . Além disso, criamos uma lista de categorias ("Categorias", "Favoritos", "Minha Estante") que aparece em telas maiores e desaparece em telas menores, utilizando media queries e a propriedade display: none. Também ocultamos o ícone de coração e o menu hambúrguer em telas grandes, garantindo que apareçam apenas em dispositivos móveis.
    . Em resumo, esta aula focou em:
        * Adicionar e estilizar o título "Alura Books" no header.
        * Importar e aplicar a fonte "Josephine Sans".
        * Criar uma lista de categorias responsiva.
        * Ocultar elementos específicos em diferentes tamanhos de tela.

- Nesta aula, o foco foi adicionar e estilizar a lista de categorias no cabeçalho do site para telas tablet e desktop, garantindo que ela se comporte de forma responsiva.
    1. Primeiro, foi adicionado um input do tipo checkbox e um label no HTML para criar o item de categorias. Em seguida, a lista de categorias foi inserida no HTML, aproveitando a estrutura de lista já existente no código.
    2. No CSS, foi utilizada a mesma lógica do menu hambúrguer para exibir a lista de categorias quando o checkbox está marcado. Além disso, foi definido um width: auto para ajustar o tamanho da lista e o input foi ocultado para melhorar a aparência.
    3. Com isso, a lista de categorias foi implementada de forma completa e responsiva, aproveitando o código já existente e evitando a necessidade de definir positions novamente.

- justify-content e align-items são propriedades do CSS Flexbox que controlam o alinhamento de itens dentro de um contêiner flexível, mas eles atuam em dimensões diferentes.
    . **justify-content**: Alinha os itens ao longo do eixo principal (main axis) do contêiner flexível. Por padrão, o eixo principal é horizontal.
    . **align-items**: Alinha os itens ao longo do eixo transversal (cross axis) do contêiner flexível. Por padrão, o eixo transversal é vertical.

- Nesta aula, foram feitos ajustes de responsividade no layout do site AluraBooks para telas maiores (a partir de 1024px) utilizando Media Queries. 
    As alterações foram aplicadas nas seguintes seções:
        . **Banner**: Aumentou-se o tamanho do título e diminuiu-se a largura da barra de pesquisa.
        . **Carrossel**: Aumentou-se o tamanho do título, diminuiu-se o tamanho do carrossel e exibiu-se os botões de navegação.
        . **Card**: Diminuiu-se a largura e centralizou-se o card.
        . **Tópicos**: Aumentou-se o tamanho dos títulos e dos links.
        . **Contato**: Utilizou-se Flexbox para alinhar os elementos, diminuiu-se a largura do input de e-mail e ajustou-se o tamanho do título.

- **space-around**: Distribui o espaço de forma que haja um espaço igual ao redor de cada item. Isso significa que haverá espaço tanto entre os itens quanto entre os itens e as bordas do container.
- **space-between**: Distribui o espaço de forma que o primeiro item fique colado à borda inicial e o último item fique colado à borda final. O espaço restante é distribuído uniformemente entre os itens.

***Parte 5***

- Nesta aula, adaptamos o layout do cabeçalho do Alura Books para telas de desktop (1728px), utilizando Media Queries no CSS. As principais mudanças foram:
    . Organização dos ícones: Movemos os ícones de "categorias", "favoritos" e "minha estante" para a esquerda.
    . Adição de texto: Adicionamos textos descritivos ("Minha sacola" e "Meu perfil") ao lado dos ícones de sacola e perfil.
    . Ajustes de CSS: Utilizamos display: flex e align-items: center para alinhar os ícones e textos, removemos o sublinhado padrão dos links com text-decoration: none e ajustamos as margens com padding e margin-right: auto.
    . Responsividade: Escondemos os textos descritivos em telas menores e os exibimos apenas no layout de desktop.

- Nesta aula, aprendemos a adicionar interações com o usuário em nosso projeto, utilizando pseudo-classes e combinadores CSS.
    1. Primeiro, alteramos o ícone do menu e o fundo quando o menu está aberto, tanto no mobile quanto no tablet. Para isso, usamos o         combinador ~ para procurar elementos que seguem um determinado elemento e o combinador > para procurar elementos dentro de outro elemento. Também usamos a pseudo-classe :checked para detectar quando um input está selecionado.
    2. Em seguida, no tablet, adicionamos um efeito de hover aos itens da lista do menu, alterando o fundo e a cor da fonte quando o mouse passa por cima. Para isso, usamos a pseudo-classe :hover e a propriedade -webkit-text-fill-color para alterar a cor da fonte que tinha um background associado.
    3. Por fim, fui desafiada a adicionar mais interações à página, usando a criatividade e as pseudo-classes aprendidas.
    **Analogia**
    Imagine que o CSS é como um maestro de uma orquestra (seu HTML). O maestro (CSS) dita como cada instrumento (elemento HTML) deve soar e se comportar em diferentes momentos.
    **Pseudo-classes**: Pense nas pseudo-classes como "estados de espírito" dos seus elementos HTML. Por exemplo, :hover é como se o elemento ficasse "animado" quando o mouse se aproxima, mudando sua aparência para mostrar essa animação. É como um ator que muda sua expressão facial dependendo da situação.
    **Combinadores CSS**: Os combinadores são como as relações entre os membros da orquestra.
    O **combinador de til (~)** é como dizer: "procure outro instrumento da mesma família (classe) que esteja tocando depois deste".
    O **sinal de maior que (>)** é como dizer: "procure o instrumento que está diretamente dentro deste grupo".
    **checked**: Imagine que o input é como um interruptor de luz. Quando está checked, a luz acende (o menu abre). O CSS usa essa informação para mudar a aparência de outros elementos, como o ícone do menu, para indicar que o menu está aberto.
    **-webkit-text-fill-color**: No início do projeto, a cor azul degradê na fonte foi como pintar o fundo da letra e torná-la transparente. O -webkit-text-fill-color é como preencher novamente a letra com uma cor sólida, permitindo que ela se destaque sobre o fundo azul.
    Espero que essas analogias ajudem a clarear o conteúdo da aula! Se tiver mais alguma dúvida ou quiser explorar outros tópicos, é só perguntar.

***Parte 5***



