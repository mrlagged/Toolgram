# Toolgram

Base: TGX-Android/Telegram-X, commit `65d87dec04e77f9fe7307e9e7c3bb37c5cbb9364` (build 1837). O fork distribui as alterações Java como um patch versionado em `toolgram-media.patch`. O workflow aplica o patch antes de compilar. Para compilar localmente, execute `git apply --check toolgram-media.patch && git apply toolgram-media.patch` na raiz de um checkout limpo.

## Mídia

| Arquivo alterado pelo patch | Comportamento |
| --- | --- |
| ui/MessagesController.java | Envia o vídeo original com InputFileLocal dentro de InputVideo e InputMessageVideo. Lê duração, dimensão e rotação com MediaMetadataRetriever, pede a miniatura JPEG ao gerador existente e habilita supportsStreaming. Trata vídeos silenciosos como vídeo. Quando recebe content://, copia os bytes para o cache e mantém a cópia disponível para o upload. Também prepara InputMessageSticker e verifica a permissão de envio. |
| loader/ImageGalleryFile.java | Habilita o envio original para vídeos sem edições. |
| component/attach/MediaBottomGalleryController.java | Adiciona Send as sticker ao menu de envio para uma imagem local selecionada sem legenda, spoiler, autodestruição ou edições pendentes. |
| filegen/TdlibFileGenerationManager.java | Converte a imagem para WebP em segundo plano. Decodifica com amostragem, aplica orientação EXIF, centraliza a imagem preservando a proporção e o canal alfa e reduz a qualidade se necessário. |
| app/src/main/res/values/ids.xml | Declara o ID da ação na galeria. |
| app/src/main/res/values/strings.xml | Adiciona o nome da ação e a mensagem de erro de leitura de vídeo. |

Os caminhos Java são relativos a `app/src/main/java/org/thunderdog/challegram/`. A figurinha é avulsa, com saída de 512 × 512 e até 512 KiB. O fundo de um JPG permanece na imagem. Os controles de compressão habituais continuam disponíveis. Para enviar um vídeo intacto, segure o botão de envio e escolha **Enviar original**.

## Compilação

`.github/workflows/toolgram.yml` gera um APK de depuração para ARM64 pelo GitHub Actions, verifica a assinatura e disponibiliza o APK com seu SHA-256. O workflow usa as versões do arquivo version.properties. Para configurar credenciais próprias, defina os secrets TELEGRAM_API_ID e TELEGRAM_API_HASH em conjunto. Na ausência de ambos, Gradle usa os valores de exemplo do upstream para o build experimental. A assinatura de depuração do runner pode variar entre execuções.

A aba Actions registra o resultado de cada tentativa. Para testar em aparelho, compare o SHA-256 de um vídeo enviado com o original e confira orientação vertical, vídeo silencioso e transparência da figurinha no cliente destinatário.

## Primeira compilação confirmada

A execução inicial parou em `tput` durante o setup do Rust. O workflow passou a definir `TERM=xterm` e liberar espaço no runner temporário para as dependências nativas. A [execução 48040415814](https://github.com/mrlagged/Toolgram/actions/runs/48040415814), no commit `7364ab47`, compilou com sucesso, verificou a assinatura via apksigner e publicou o [artefato ARM64](https://github.com/mrlagged/Toolgram/actions/runs/48040415814/artifacts/16158199089) com o APK e SHA256SUMS. Os testes de envio e recepção em aparelho continuam pendentes.

## Toolgram 0.1.0

O primeiro APK foi instalado e o usuário confirmou o envio de vídeo original e de uma imagem grande como figurinha. Esta revisão troca o ícone de arquivo pelo de sticker e disponibiliza a mesma ação na galeria e no visualizador aberto pela galeria. A opção de sticker exige uma única imagem compatível. O envio sem compressão usa o documento original para fotos e uma mensagem de vídeo original para vídeos.

MediaSendLabels resolve os dois textos pelo idioma ativo do aplicativo, com variantes para os idiomas listados no catálogo Android X e fallback para o idioma-base. Em português, os nomes são **Enviar como Sticker** e **Enviar sem Compressão**.

No Android 11 ou superior, a geração da figurinha testa primeiro WebP sem perdas. Quando o arquivo ultrapassa 512 KiB, testa WebP com perdas a partir da qualidade 100 e reduz um ponto por tentativa até caber. Em versões anteriores usa o codificador WebP disponível no Android, também começando em 100. O limite de resolução permanece em 512 px. Imagens simples podem atingir sua melhor qualidade usando bem menos bytes.

O README e a seção About apresentam o Toolgram. A primeira release pública distribui o APK de depuração ARM64 e seu SHA-256. O GitHub Actions compara o certificado do APK com o do primeiro build testado.

## Toolgram 0.1.1

Correção do encerramento ao enviar um sticker pela prévia, relatado no Galaxy M35 com Android 15. Depois que o controlador aceita o envio, a prévia fecha o painel de anexos sem animação e usa sua própria animação para voltar à conversa, como no envio normal por essa tela. O envio pela grade conserva o fechamento animado. MediaLayout usa a animação alternativa quando o botão necessário para centralizar o efeito circular está ausente.

## Toolgram 0.1.2

A ação Enviar como Sticker preserva a resolução e a proporção da imagem. WebP estático sem rotação pendente é copiado byte a byte. Outros formatos são decodificados na resolução original, orientados por EXIF e gravados em WebP sem perdas. O APK distribuído usa o codificador do Android 13 ou superior. Em builds legados anteriores ao Android 10, apenas a cópia direta de WebP estático está disponível.

Removidos o quadro transparente de 512 × 512, a redução de qualidade e o teto local de 512 KiB. A mensagem informa as dimensões visuais da galeria para aproveitar o alinhamento à direita já usado no chat para stickers enviados. Margens que já fazem parte da imagem são preservadas. A TDLib pode apresentar stickers grandes recebidos em chats secretos como documentos. A alteração afeta os novos envios.
