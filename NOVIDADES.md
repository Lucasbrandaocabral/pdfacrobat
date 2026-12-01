# Novidades

O que mudou em cada versão do PDF Acrobat, da mais nova para a mais antiga. A mesma lista aparece no programa (**Ajuda → Novidades**, ou **Novidades** na tela inicial e na janela **Sobre**) e na página de cada versão em [Releases](https://github.com/Lucasbrandaocabral/pdfacrobat/releases).

<!--
Para a próxima versão: escreva no topo uma parte "## " com o número que ela
vai ter (o mesmo da tag, sem o "v") e um item "- " por mudança, começando por
um título curto em **negrito**. Ao publicar a versão, essa parte vai para a
página dela no GitHub e para o aviso de novidades do programa.

Recurso novo com animação: termine o item com um comentário "demo: nome", com
o nome de uma das cenas de src/demos.js (veja os itens da 1.12.0). No programa,
ele vira um cartão com a animação e o botão Experimentar; na página do GitHub,
o comentário não aparece. Correções ficam sem animação.
-->

## 1.14.5

- **Folha em branco com resolução alta**: com 1200 ou 2400 DPI, numa impressora que não tem essa resolução, a folha saía em branco. Agora a lista **Resolução** só mostra as resoluções que a impressora diz ter (no Windows) ou, sem essa informação, Normal e 600 DPI. Quem tinha escolhido 1200 ou 2400 volta para a padrão da impressora. Para letras e fotos mais nítidas, use a **Qualidade da impressora** mais alta.

## 1.14.4

- **Papel fotográfico pelo próprio app**: no Windows, a janela de impressão mostra o **Tipo de papel** (papel comum, fotográfico brilhante, fosco...), a **Qualidade da impressora** e as resoluções que a sua impressora tem, como 5760 × 1440 DPI, sem precisar abrir as preferências da impressora. A escolha vale só para aquela impressão: depois, a impressora volta ao que estava.
- **Resolução até 2400 DPI**: a **Alta definição** virou a lista **Resolução**, que no programa de computador vai até 2400 DPI (a impressora usa a mais próxima que tiver).

## 1.14.3

- **Imprimir letras pequenas e etiquetas**: na janela de impressão, **Alta definição (600 DPI)** deixa as letras pequenas mais nítidas, e **Preto puro** tira o contorno cinza das letras e dos códigos de barras, que nas impressoras térmicas de etiqueta sai borrado ou pontilhado. As duas opções ficam lembradas para a próxima impressão.
- **Colar imagens**: copie uma imagem no navegador (botão direito → **Copiar imagem**), tire um print da tela ou copie um arquivo de imagem no Explorador de Arquivos e cole no documento com **Ctrl+V**, ou pelo botão direito → **Colar imagem aqui**, que põe a imagem no ponto clicado. Ela entra no tamanho natural (até metade da página) e já abre na caixa de imagem, para mover e mudar o tamanho. Sem documento aberto, a imagem colada vira um PDF novo.

## 1.14.2

- **Botão direito no documento**: no programa de computador o botão direito não fazia nada fora do modo Editar. Agora ele abre um menu: com um texto selecionado, **Copiar**, **Destacar**, **Sublinhar**, **Tachar**, **Localizar** e **Substituir**; em qualquer ponto da página, **Adicionar nota aqui**, **Adicionar texto aqui**, **Editar texto e imagens**, **Girar esta página**, **Imprimir** e o zoom. Nos campos de texto (busca, nomes), o botão direito traz **Recortar**, **Copiar**, **Colar** e **Selecionar tudo**.

## 1.14.1

- **Ver novidades travava em "Instalando a atualização…"**: depois de atualizar, se o programa terminasse de procurar atualizações em segundo plano enquanto o aviso "Atualizado para a versão…" estava na tela, o botão **Ver novidades** mostrava "Instalando a atualização…" e o programa ficava parado. Agora ele abre as novidades.

## 1.14.0

- **Parágrafo inteiro, mesmo com negrito e itálico**: ao editar um texto, o clique agora pega o parágrafo todo também quando ele tem palavras em negrito ou em itálico no meio (antes, cada pedaço virava uma caixa separada). Cada trecho continua com a fonte dele, e o que você digita dentro de um trecho em negrito sai em negrito. Parágrafos com a primeira linha bem recuada e com espaço duplo entre as linhas também são reconhecidos. <!-- demo: estilos -->
- **Alinhamento automático ao arrastar**: ao mover um objeto, um texto ou uma imagem, ele gruda quando chega perto da borda ou do meio de outro item da página (ou do meio e das bordas da página), e uma linha rosa mostra com o que alinhou, como no Canva. <!-- demo: alinhar -->
- **Localizar e substituir**: em **Editar → Substituir** (Ctrl+H), troque uma palavra, uma data ou um valor no documento inteiro de uma vez. Cada troca sai com a fonte, o tamanho e a cor do lugar, e dá para desfazer com Ctrl+Z.
- **Formatar só um trecho**: ao editar um texto, selecione uma palavra ou uma frase e use **N**, **I** ou a cor: só o trecho muda, o resto continua como estava.
- **Organizar objetos**: o botão **Organizar** da barra da seleção alinha vários objetos (à esquerda, ao centro, à direita, em cima, no meio, embaixo), deixa o mesmo espaço entre eles e traz para frente ou envia para trás.
- **Botão direito**: em **Editar texto e imagens**, o botão direito num objeto abre o menu com copiar, colar, duplicar, girar, organizar e excluir.
- **Pincel de formatação**: na barra do texto, o pincel copia a fonte, o tamanho, a cor, o negrito e o itálico; o próximo texto clicado fica igual.
- **Ímã ao mudar o tamanho**: puxando a borda de uma imagem, ela gruda na borda dos outros itens e da página.
- **Recuperar o que não foi salvo**: se o programa ou o navegador fechar sem querer, ao abrir de novo ele oferece de volta os documentos com as alterações.
- **Voltar onde parou**: um documento reaberto volta na página e no zoom em que estava.
- **Busca de comandos**: Ctrl+K (ou o botão ⌘ no alto) abre uma busca: digite "tarjar", "dividir" ou "senha" e vá direto à ferramenta.
- **Abas**: arraste as abas para mudar a ordem dos documentos abertos.
- **Compartilhar no celular**: o botão de compartilhar manda o documento direto para o WhatsApp, o e-mail ou outro app.
- **Atualização por dentro do app (Android)**: a versão nova é baixada pelo próprio app, com o andamento na tela, e o botão **Instalar** abre o instalador do Android.
- **Zoom com dois dedos**: no celular e em telas de toque, afaste ou aproxime dois dedos sobre a página para aumentar ou diminuir o zoom.

## 1.13.0

- **Girar objetos e textos**: em **Editar texto e imagens**, a alça redonda embaixo do que está selecionado gira qualquer objeto (imagem, desenho, parágrafo) em volta do meio dele, e os botões ↺ e ↻ da barra giram 90°. Perto de um ângulo reto, ele gruda; com Shift, gira de 15 em 15 graus. Ao escrever ou editar um texto, a mesma alça ao lado da de mover gira as letras, com a fonte escolhida. No celular, é só arrastar a alça com o dedo. <!-- demo: girar -->
- **Duplicar imagens**: na caixa que abre ao clicar numa imagem, o botão **Duplicar** põe uma cópia ao lado, já aberta para mover ou mudar o tamanho. Arrastar a imagem com Alt (ou Ctrl) deixa o original no lugar e leva a cópia, como nos objetos e no texto. No celular, o botão aparece só com o ícone.
- **Novidades com animações**: cada recurso novo aparece num cartão com uma animação curta mostrando como usar e um botão **Experimentar**, que já abre a ferramenta certa (sem documento aberto, pede um PDF antes). Um clique na animação pausa. As correções continuam numa lista simples.

## 1.12.0

- **Mover, copiar e colar objetos**: em **Editar texto e imagens**, como no Acrobat, qualquer objeto da página (parágrafo, imagem, desenho, degradê) pode ser arrastado para outro lugar, também os de dentro dos grupos dos PDFs do Canva. Vários de uma vez com Shift+clique ou arrastando uma área em volta; **Copiar**, **Recortar** e **Colar** (Ctrl+C, Ctrl+X, Ctrl+V) levam para outra página ou para outro documento aberto; Delete exclui e as setas movem aos poucos. O que estava por cima continua por cima. <!-- demo: mover -->
- **Duplicar com Alt**: arrastar um objeto com Alt (ou Ctrl) deixa o original no lugar e cria uma cópia. Editando um texto, arrastar a alça com Alt duplica o texto com a mesma fonte, o mesmo tamanho e as mesmas cores. <!-- demo: duplicar -->
- **No celular**: toque num desenho ou segure o dedo em qualquer objeto para selecionar, toque em outros para juntar e arraste a seleção; segure o dedo numa parte vazia da página para **Colar aqui**. <!-- demo: celular -->
- **Espaço com a fonte original do PDF**: em alguns PDFs (comum com fontes como a Avenir), o espaço digitado ao editar um texto aparecia como um quadrado, na caixa, na lista de fontes e no PDF salvo. Agora ele sai normal.
- **Edições no lugar certo**: em alguns PDFs, um texto, uma assinatura ou uma imagem acrescentados podiam sair deslocados ou em outro tamanho. E muitas edições na mesma página não deixam mais o conteúdo dela cada vez mais aninhado.

## 1.11.0

- **Novidades**: depois de atualizar, o programa avisa e mostra o que mudou. A lista de todas as versões fica em **Ajuda → Novidades**, na tela inicial e na janela **Sobre**.
- **Mais rápido em computador com HD**: editar, desfazer e refazer ficaram mais rápidos (o motor que desenha o PDF não é mais recriado a cada mudança), o programa abre mais leve e, ao abrir vários arquivos de uma vez, lê um de cada vez.
- **Proteção mantida ao editar**: editar um PDF protegido mantém as senhas e as restrições originais, sem perder o título e o autor.
- **Tarjas mais seguras**: o que fica debaixo da tarja não sobra em lugares escondidos do arquivo (formulários, texto de acessibilidade, marcadores), e as páginas que não dá para limpar pedaço por pedaço viram imagem.
- **Salvar com segurança**: no computador, o arquivo novo é gravado inteiro antes de substituir o antigo; edições feitas em sequência não se perdem; o que foi apagado (páginas, textos, imagens) sai mesmo do arquivo.
- **Páginas e imagens**: mover e inserir páginas mantém o tamanho e o giro; extrair e dividir levam só as páginas escolhidas; comprimir não estraga imagens com transparência; fotos do celular entram em pé.
- **Assinatura digital**: aviso antes de assinar de novo um documento que já tem assinatura.
- **Desenho à mão livre**: o traço não se perde ao trocar de ferramenta pelo teclado.
- **Mais seguro no computador e no Android**: o programa só lê e grava os arquivos que você escolheu, as assinaturas salvas no Android não vão para o backup na nuvem e o Electron foi atualizado com uma correção de segurança.
- **Versão web**: sem internet, ela não abre mais uma página de erro guardada por engano.

## 1.10.0

- **Largura da caixa de texto**: alças nas laterais, como no Canva, para mudar a largura ao editar ou adicionar texto. O texto quebra em linhas dentro da caixa e é gravado assim no PDF, inclusive em páginas giradas. <!-- demo: largura -->

## 1.9.0

- **Editar parágrafos inteiros**: um clique numa palavra seleciona o parágrafo todo, como no Acrobat. O texto se reorganiza na caixa enquanto você edita, mantendo o alinhamento (inclusive justificado) e o espaço entre as linhas. <!-- demo: paragrafo -->
- **Linhas inteiras**: a edição junta os pedaços de uma mesma linha, mesmo em PDFs que guardam cada palavra separada.

## 1.8.0

- **Visual novo**: logo, cores da marca, fonte Inter e tela inicial com os atalhos principais, no tema claro e no escuro.
- **Janelas do próprio programa**: salvar ao fechar, avisos e Sobre com a cara do app, no lugar das janelas do sistema.
- **Indicador de processamento** mais leve, também no celular.

## 1.7.0

- **Dividir PDF** numa tela como a do iLovePDF: por intervalos (personalizados, fixos ou no modo inteligente), por páginas ou por tamanho. Excluir várias páginas de uma vez. <!-- demo: dividir -->
- **Recortar páginas**: moldura ajustável, margens em centímetros e corte automático das margens brancas. <!-- demo: recortar -->
- **Tarjar informações**: marque áreas ou pesquise (CPF, CNPJ, e-mail, nomes); o que fica debaixo da tarja sai de verdade do arquivo. <!-- demo: tarjar -->
- **Reparar PDF**: recupera arquivos danificados e diz o que foi consertado. Um PDF com senha continua protegido.

## 1.6.0

- **Impressão**: janela própria, como a do Acrobat, com visualização: tamanho da página, pôster, várias páginas por folha e livreto. No computador, imprime direto na impressora escolhida. <!-- demo: imprimir -->

## 1.5.0

- **Edição de texto refeita**: o texto antigo sai do PDF e o novo entra com a fonte que você quiser, inclusive a original.
- **127 fontes do Google Fonts** para escrever no PDF.
- **Links**: ao editar texto, um link do PDF por cima não abre; o clique é para editar.
- **Celular**: a janela de assinatura não abre o teclado quando o nome já está preenchido.

## 1.4.0

- **App para Android**: APK nas Releases, com Abrir com, Compartilhar, salvar no mesmo arquivo e imprimir.
- **Miniaturas**: mover uma página não deixa mais páginas em branco, e dá para excluir e mover direto na miniatura.
- **Assinatura**: caixa ajustável antes de concluir e prévia exata ao editar imagens.

## 1.3.0

- **Preencher e assinar**, como no Acrobat: assinatura digitada (com estilos de letra), desenhada ou de imagem; assinatura e iniciais salvas; marcas ✓ ✗ ● e a data de hoje. <!-- demo: assinar -->

## 1.2.1

- **Segurança**: Electron atualizado com correções de segurança.

## 1.2.0

- **Atualização automática**: o programa procura versões novas, baixa em segundo plano e instala ao fechar (no macOS, baixa o instalador).
- **Versão web** atualizada a cada mudança, para usar no navegador e no celular.

## 1.1.0

- **Abas** para vários documentos, desfazer e refazer, e arquivos recentes.
- **Painel lateral**: miniaturas, marcadores e lista de comentários.
- **Comentar**: sublinhar, tachar, notas, formas (retângulo, elipse, linha e seta) e carimbos.
- **Editar texto e imagens**: clique no texto para editar; mova, redimensione, troque ou exclua imagens.
- **Marca d'água, cabeçalho, rodapé e numeração de páginas**.
- **Dividir, converter** (em imagens, texto ou Word) e **comprimir**.
- **Proteger com senha** (AES-256) e restrições, e remover a senha.
- **Assinatura digital** com certificado A1 (.pfx ou .p12).
- **OCR**: reconhece o texto de PDFs escaneados (português e inglês), sem internet.
- **Comparar** duas versões de um PDF, com as diferenças destacadas lado a lado.
- **Versão web e celular**, que pode ser instalada como app.

## 1.0.0

- **Primeira versão**: ler PDFs (rolagem contínua, miniaturas, zoom, busca, links e senha), destacar, escrever, desenhar e pôr imagens, preencher formulários e assinar.
- **Páginas**: girar, excluir, inserir, reordenar, extrair e combinar arquivos; criar PDF a partir de imagens e imprimir.
- **Instaladores** para Windows, macOS e Linux.
