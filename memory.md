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
