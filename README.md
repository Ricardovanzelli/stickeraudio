# StickerAudio Web — versão 0.3

Editor web/PWA para celular, com remoção automática do fundo de fotos de pessoas.

## Recursos
- Escolher foto da galeria.
- Remover automaticamente o fundo de uma pessoa usando MediaPipe Image Segmenter.
- Ajustar o limiar da borda do recorte.
- Restaurar a foto original.
- Enquadramento quadrado com zoom e deslocamento horizontal/vertical.
- Girar a imagem em passos de 90 graus.
- Contorno branco ao redor da silhueta recortada (aproximado por sombra) ou do quadro original.
- Adicionar texto, escolher cor e tamanho.
- Gravar áudio pelo microfone ou importar arquivo.
- Ajustar início, fim e volume do áudio.
- Exportar imagem PNG transparente e áudio WAV processado.
- Salvar criações em biblioteca local via IndexedDB.
- Compartilhar os dois arquivos quando o navegador oferecer suporte.

## Como funciona a remoção de fundo
A primeira vez que o usuário toca em “Remover fundo automaticamente”, o navegador carrega a biblioteca MediaPipe Tasks Vision e o modelo Selfie Segmenter a partir dos CDNs do jsDelivr e Google Storage. A segmentação e a aplicação da máscara são feitas no navegador; a foto não é enviada a um servidor do StickerAudio. O modelo usa duas classes: fundo e pessoa.

## Limitações
- O modelo Selfie Segmenter é otimizado para pessoas em retratos/fotos, não para qualquer tipo de objeto.
- Cabelos finos, transparências, pessoas pequenas ou fundos visualmente parecidos podem resultar em recortes imperfeitos.
- A primeira utilização exige internet para baixar a biblioteca, WASM e modelo.
- O processamento pode ser pesado em aparelhos Android com pouca memória; imagens são reduzidas para até 1400 px no processamento.
- O contorno branco é uma borda aproximada gerada por sombra do canvas, não uma expansão vetorial perfeita da máscara.
- Não cria uma figurinha sonora nativa do WhatsApp; imagem e áudio continuam sendo arquivos separados.
- A biblioteca fica apenas no navegador/aparelho atual; limpar os dados do navegador pode apagá-la.

## Publicação
Envie os arquivos desta pasta para a raiz do repositório GitHub Pages, substituindo os arquivos da versão anterior.


## Referências técnicas
- MediaPipe Image Segmenter: https://developers.google.com/edge/mediapipe/solutions/vision/image_segmenter
- MediaPipe Tasks Vision para web: https://developers.google.com/edge/mediapipe/solutions/setup_web
