# StickerAudio Web — versão 0.5

Editor web/PWA para celular e computador.

## Recursos
- Escolher foto da galeria e remover automaticamente o fundo de uma pessoa com MediaPipe no navegador.
- Ajustar a borda do recorte e restaurar a foto original.
- Enquadramento quadrado, zoom, deslocamento e rotação.
- Texto personalizado com cor e tamanho ajustável; edição direta com toque/mouse.
- Gravação e importação de áudio.
- Ajuste de início, fim e volume do áudio.
- Exportação de um único vídeo com a imagem do editor e o áudio processado juntos.
- O navegador é consultado para priorizar MP4; se não suportar MP4 via MediaRecorder, exporta WebM.
- Exportação opcional da imagem PNG separada.
- Biblioteca local guarda o PNG e o vídeo com som juntos.
- Compartilhamento do vídeo único quando o navegador oferece suporte.

## Como funciona a exportação com som
O StickerAudio desenha a prévia final em um canvas, captura o vídeo e combina a faixa de áudio processada usando Web Audio e MediaRecorder. O vídeo tem fundo sólido configurável porque MP4/WebM não preservam a transparência da figurinha.

## Limitações importantes
- O arquivo gerado é um vídeo com imagem e áudio juntos, não uma figurinha sonora nativa do WhatsApp. O WhatsApp pode enviar o arquivo como vídeo; a conversão para uma figurinha com botão de alto-falante não é garantida e depende de suporte oficial do próprio WhatsApp.
- MP4 depende do suporte de gravação do navegador/dispositivo. Em navegadores sem MP4, o StickerAudio gera WebM para manter imagem e áudio no mesmo arquivo.
- A remoção automática é otimizada para pessoas e pode falhar em cabelos finos, transparências e fundos complexos.
- A remoção de fundo baixa o modelo MediaPipe na primeira utilização e precisa de internet.
- A biblioteca fica no navegador/aparelho atual; limpar os dados do navegador pode apagá-la.

## Publicação
Envie os seis arquivos desta pasta para a raiz do repositório GitHub Pages, substituindo os arquivos existentes.
