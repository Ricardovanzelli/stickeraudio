# StickerAudio Web — versão 0.1

Protótipo web/PWA para celular. Não precisa de backend nesta primeira etapa.

## O que já funciona
- Seleção de foto do aparelho e pré-visualização.
- Campo de texto opcional aplicado à exportação PNG.
- Importação de arquivo de áudio.
- Gravação de áudio pelo microfone (em navegador compatível e contexto HTTPS).
- Reprodução do áudio.
- Download separado da imagem PNG e do áudio.
- Tentativa de compartilhamento dos dois arquivos pelo menu nativo do aparelho.
- Manifest e service worker básicos para instalação/cache PWA.

## Limitações conhecidas
- Não remove o fundo automaticamente.
- Não gera uma figurinha sonora nativa do WhatsApp.
- Exporta imagem e áudio como arquivos separados.
- A gravação de áudio exige permissão do microfone e, normalmente, HTTPS.
- O compartilhamento de dois arquivos depende do navegador e do aplicativo de destino.

## Como testar pelo celular
1. Crie um projeto web estático em um serviço de hospedagem/IDE online.
2. Envie os arquivos desta pasta para a raiz do projeto.
3. Abra o endereço HTTPS no Chrome do Android.
4. Escolha uma foto, importe ou grave um áudio e teste os downloads.
5. No Chrome, use o menu ⋮ > Adicionar à tela inicial para criar um atalho instalável, quando disponível.

## Arquivos
- `index.html`: interface, estilos e lógica do protótipo.
- `manifest.json`: metadados PWA.
- `sw.js`: cache básico offline.
- `icon-192.png` e `icon-512.png`: ícones.
