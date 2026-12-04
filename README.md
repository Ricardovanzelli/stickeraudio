# StickerAudio Web — versão 0.7

StickerAudio é um estúdio web/PWA para criar figurinhas e vídeos com áudio em celulares e computadores.

## Áreas do aplicativo
- **Figurinhas:** escolha uma foto, remova o fundo de uma pessoa, ajuste enquadramento e contorno e adicione texto.
- **Figurinhas de texto:** crie uma imagem PNG transparente apenas com uma frase, sem precisar selecionar foto.
- **Vídeo + áudio:** grave ou importe áudio e exporte um único vídeo com a criação visual e o áudio.
- **Minha biblioteca:** guarde e baixe novamente PNGs e vídeos criados no mesmo navegador/aparelho.

## Edição
- Movimentação de foto e texto com toque, mouse ou gesto de pinça.
- Ajuste fino de zoom, posição, rotação, contorno, cor e tamanho do texto.
- Remoção de fundo feita no navegador usando MediaPipe.
- Gravação e importação de áudio, com ajuste de início, fim e volume.

## Privacidade e armazenamento
- Fotos, áudio e processamento são mantidos no navegador/aparelho durante a criação.
- A biblioteca usa IndexedDB local. Os itens não são sincronizados entre dispositivos.
- Limpar os dados do navegador pode apagar as criações locais.
- A remoção automática de fundo baixa o modelo MediaPipe na primeira utilização e precisa de conexão com a internet.

## Exportação e compatibilidade
- Figurinhas são exportadas como PNG com transparência.
- Vídeos incluem a imagem e o áudio no mesmo arquivo.
- O StickerAudio tenta usar MP4 quando o navegador oferece suporte a gravação nesse formato; caso contrário, exporta WebM.
- O vídeo com áudio não é uma figurinha sonora nativa do WhatsApp. A conversão depende de suporte do próprio WhatsApp e não é garantida pelo aplicativo.

## Publicação
Envie os arquivos atualizados para a raiz do repositório GitHub Pages, substituindo as versões anteriores.
