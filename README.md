# LuxeStay

Projeto acadêmico da disciplina de Desenvolvimento de Interfaces. O site permite comparar 44 hospedagens, consultar fotos e tarifas e simular uma reserva, da escolha das datas até o comprovante em **Minhas reservas**. Foi desenvolvido em HTML, CSS e JavaScript, com Bootstrap 5.3.8 no carrossel da página inicial.

## Executar no VS Code

1. Abra a pasta do repositório que contém `index.html`.
2. Com a extensão **Live Server** instalada, clique com o botão direito em `index.html` e escolha **Open with Live Server**.
3. Use o endereço local aberto pela extensão. O projeto é estático e dispensa instalação de dependências ou compilação. Para testar o cadastro, use o servidor local ou HTTPS.

## Testar o fluxo de reserva

1. Na Home, pesquise **Brasília** e abra **Brasília Palace Hotel**. Outra entrada para o catálogo é a seção **Black Friday**.
2. Escolha datas futuras e informe os hóspedes. Na estimativa, confira o número de noites, os quartos e o desconto da hospedagem.
3. Avance para o pagamento. Se for o primeiro acesso, entre ou crie uma conta demonstrativa. Após o acesso, o site retoma a reserva com os dados da viagem.
4. Selecione **Pix** para ver o desconto adicional de 5% ou **Cartão de crédito** para consultar o valor em até seis parcelas sem juros.
5. Confirme a simulação e abra **Minhas reservas** para conferir o código e o valor registrado no perfil.

**Exemplo de cálculo.** Para duas noites em um quarto do Brasília Palace Hotel, a diária de R$ 540,00 resulta em R$ 1.080,00. A oferta de 15% reduz a estadia para R$ 918,00. Os 5% do Pix incidem sobre esse último valor, chegando a **R$ 872,10**. O checkout calcula os descontos em centavos.

Contas demonstrativas, reservas e preferências ficam no `localStorage` do navegador. O `sessionStorage` guarda o retorno ao pagamento durante o login. Os acessos por Google, Apple e Facebook, os pagamentos e o envio do formulário de contato são simulados. Use dados fictícios para testar.

## Estrutura do projeto

| Arquivos | Função |
| --- | --- |
| `index.html`, `hospedagens.html` | Busca, carrossel Black Friday, destaques e catálogo com filtros. |
| `detalhes.html`, `reserva.html`, `pagamento.html` | Detalhes do hotel, estimativa da estadia, pagamento e comprovante. |
| `login.html`, `perfil.html`, `contato.html` | Acesso e cadastro, consulta de reservas e formulário de contato. |
| `css/style.css` | Tipografia Inter, paleta, navegação, botões, layout responsivo e temas claro e escuro. As folhas em `css/` complementam os estilos de detalhes, reserva, pagamento e conta. |
| `js/hospedagens.js`, `js/dados-detalhes.js` | Dados do catálogo e informações complementares sobre cada hospedagem. |
| `js/script.js` | Pesquisa, filtros, datas, carrossel, preferências de acessibilidade e formulário de contato. |
| `js/detalhes.js`, `js/reserva.js`, `js/pagamento.js` | Galeria, estimativa de preço, descontos, parcelas e confirmação. O QR Code do Pix é gerado com `js/vendor/qrcode.js`. |
| `js/conta.js`, `js/campos-conta.js`, `js/login.js`, `js/perfil.js` | Sessão local, validação dos formulários de conta, acesso e histórico de reservas. |
| `images/` | Fotos locais e ícones. Algumas fotos do catálogo e das galerias são carregadas de fontes externas. |

## Construção e referências

1. A base em HTML organiza as páginas com navegação, rodapé e controles de acessibilidade compartilhados. A busca ganhou um banner fotográfico, atalhos por cidade e abas por tipo de hospedagem.
2. O catálogo centraliza diárias, fotos e descontos. O carrossel abre os detalhes do hotel pelo ID. Os parâmetros na URL levam as datas e os hóspedes de uma etapa à seguinte.
3. O pagamento reúne a escolha do método e o resumo da compra. A confirmação vincula o comprovante à conta ativa para consulta posterior no perfil.
4. A revisão visual adotou Inter, azul-escuro `#003B95` na marca, azul `#006CE4` nas ações e amarelo `#FFB700` na moldura da busca. O menu **Acessibilidade** permite alternar o tema e ampliar o texto. O foco visível ajuda a acompanhar a navegação por teclado.

A Trivago serviu de referência para a busca e para fotos e preços de referência de 35 hospedagens. As tarifas apresentadas são demonstrativas. O Booking.com orientou a revisão do cabeçalho e dos botões. O Bootstrap é carregado via CDN e o carrossel dispõe de controles locais quando o JavaScript da biblioteca está indisponível. A WCAG 2.2 orientou as decisões de contraste e foco. O ChatGPT foi utilizado como assistente na reorganização da interface e do código.

[Trivago](https://www.trivago.com.br/) · [Booking.com](https://www.booking.com/) · [Documentação do Bootstrap 5.3](https://getbootstrap.com/docs/5.3/) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

## Histórico do projeto

- [Planejamento e identidade visual](https://github.com/gabriel-aalmeida/Desenvolvimento-de-Interfaces/blob/993724857dc4ecf0dd2ed43431784081600fe81f/README.md)
- [Versão anterior com a página de detalhes](https://github.com/gabriel-aalmeida/Desenvolvimento-de-Interfaces/tree/f5c9d0a02ef847f7ac550db37463cdcde593012a)
- [Histórico de commits na branch principal](https://github.com/gabriel-aalmeida/Desenvolvimento-de-Interfaces/commits/main)

Para rodar uma versão anterior, baixe o código do commit desejado e abra o respectivo `index.html` com o Live Server.
