# DropBoss

**Baixador universal para Android.** Salva imagens e vídeos de sete
plataformas, e mostra o vídeo antes de você gastar rede baixando.

🇧🇷 Português · [🇬🇧 English](#english)

---

## O que é

Um app Android que recebe um link e salva a mídia dele no seu aparelho.
Funciona com **Instagram, YouTube, TikTok, Facebook, X, Threads e LinkedIn**.

O que ele faz de diferente: **toca o vídeo dentro do app antes de baixar.**
Link errado se descobre na hora, não depois de 255 MB.

- Lista todas as resoluções que a origem oferece, com o tamanho de cada arquivo:
  o real sempre que a plataforma informa ou o app consegue medir, e uma conta pela
  taxa de bits quando não dá
- Extrai só o áudio, quando é isso que você quer
- Carrossel com seleção item a item
- Salva em `Movies/DropBoss`, `Music/DropBoss` e `Pictures/DropBoss`, com nome datado

## Baixar

A versão mais recente está em **[Releases](../../releases/latest)**.

Baixe o arquivo `.apk` e abra no celular.

## Instalar

O DropBoss não está na Play Store, então o Android vai avisar que é de "fonte
desconhecida". Isso é esperado.

1. Abra o `.apk` baixado
2. O Android pergunta se permite instalar dessa origem — toque em **Configurações**
3. Ative a permissão para o app que está abrindo o arquivo (geralmente o navegador
   ou o gerenciador de arquivos)
4. Volte e confirme a instalação

Se o Play Protect avisar que o app é desconhecido, toque em **Mais detalhes** e
depois em **Instalar mesmo assim**. Em celular Samsung com o **Bloqueador
automático** ligado, a instalação é barrada: desligue em Configurações →
Segurança e privacidade → Bloqueador automático.

Para atualizar, é o mesmo caminho: o app avisa em **Ajustes** quando sai versão
nova, e a nova se instala por cima da antiga sem apagar downloads nem logins.

Na primeira abertura o app leva uns 15 segundos preparando o motor de download, e
pede permissão de notificação. **Aceite** — é ela que mostra o progresso e mantém
o download vivo com o app fechado.

## Conferir o arquivo

Você está instalando software fora da loja. Confira que o arquivo é mesmo o nosso:

**SHA-256 do APK** — compare com o publicado na Release que você baixou.

**Impressão digital do certificado de assinatura:**

```
SHA-256  B6:98:CC:F2:AC:7B:CB:13:87:38:D1:BD:80:C0:9B:7D:66:C2:FF:01:C0:60:9B:79:C3:6D:F2:CE:C2:B3:88:10
```

Toda versão é assinada com a mesma chave. Se a impressão digital for outra, **não
é nossa** — não instale.

## Por que não está na Play Store

Porque a política da loja não admite aplicativo que baixe mídia de outras
plataformas, e porque o motor de download se atualiza sozinho para acompanhar as
mudanças dos sites — o que a Play também não permite.

Preferimos ser honestos sobre isso a publicar uma versão capada.

## Privacidade

Nada do que você baixa passa por nós. As sessões que você abre nas plataformas
ficam no armazenamento privado do app, no seu aparelho, e nunca saem dele. Não há
analytics, não há rastreador, não há conta para criar.

Fora as plataformas, o app só fala com dois endereços:

- **Este repositório no GitHub**, para saber se saiu versão nova. É uma consulta
  pública: não leva conta, identificador nem nada do que você baixou.
- **O portal do DropBoss**, só quando você manda um relato de erro. Vão o que você
  escreveu, o link, a versão do app e do Android, o modelo do aparelho e o
  diagnóstico da última leitura — e o app mostra na tela o que vai junto antes de
  enviar.

## Encontrou um erro?

Relate pelo próprio app, em **Ajustes → Relatar**. O relato leva junto o
diagnóstico técnico do que aconteceu, que é o que permite consertar sem ficar
perguntando.

Se preferir, abra uma [issue](../../issues).

## Apoiar

O DropBoss é gratuito e sem anúncios. O que ele precisa é de manutenção: as
plataformas mudam os sites o tempo todo e quebram a leitura dos links. Só para o
app achar a foto certa no Threads foram quatro correções seguidas.

Se ele te serve, uma doação ajuda a manter isso em dia.

**Pix (chave aleatória):**

```
199c2eeb-fa9d-45e9-b607-0bef0429d389
```

Não há versão paga, nem recurso bloqueado, nem anúncio. Doar não desbloqueia
nada — só mantém o app atualizado.

## Aviso

O DropBoss é uma ferramenta. O que você baixa, e o uso que faz disso, é
responsabilidade sua. Respeite os direitos de quem publicou o conteúdo.

---

<a name="english"></a>

# DropBoss — English

**Universal downloader for Android.** Saves images and videos from seven
platforms, and plays the video before you spend data downloading it.

[🇧🇷 Português](#dropboss) · 🇬🇧 English

## What it is

An Android app that takes a link and saves its media to your device. Works with
**Instagram, YouTube, TikTok, Facebook, X, Threads and LinkedIn**.

What sets it apart: **it plays the video inside the app before downloading.** You
find out it's the wrong link now, not after 255 MB.

- Lists every resolution the source offers, with each file's size: the real one
  whenever the platform reports it or the app can measure it, and a figure worked
  out from the bitrate when it can't
- Extracts audio only, when that's what you want
- Carousels with item-by-item selection
- Saves to `Movies/DropBoss`, `Music/DropBoss` and `Pictures/DropBoss`, with a
  dated filename

## Download

The latest version is under **[Releases](../../releases/latest)**.

Download the `.apk` and open it on your phone.

## Install

DropBoss is not on the Play Store, so Android will warn you about an "unknown
source". That's expected.

1. Open the downloaded `.apk`
2. Android asks whether to allow installs from that source — tap **Settings**
3. Enable the permission for the app opening the file (usually your browser or
   file manager)
4. Go back and confirm

If Play Protect warns that the app is unknown, tap **More details** and then
**Install anyway**. On a Samsung phone with **Auto Blocker** on, the install is
blocked: turn it off in Settings → Security and privacy → Auto Blocker.

Updating is the same path: the app tells you in **Settings** when a new version is
out, and it installs over the old one without erasing downloads or logins.

On first launch the app spends about 15 seconds preparing its download engine and
asks for notification permission. **Allow it** — that's what shows progress and
keeps downloads alive when the app is closed.

## Verify the file

You're installing software from outside the store. Check that the file is really
ours:

**APK SHA-256** — compare against the one published in the Release you downloaded.

**Signing certificate fingerprint:**

```
SHA-256  B6:98:CC:F2:AC:7B:CB:13:87:38:D1:BD:80:C0:9B:7D:66:C2:FF:01:C0:60:9B:79:C3:6D:F2:CE:C2:B3:88:10
```

Every release is signed with the same key. A different fingerprint means **it
isn't ours** — don't install it.

## Why it isn't on the Play Store

Because store policy doesn't allow apps that download media from other platforms,
and because the download engine updates itself to keep up with site changes —
which the Play Store doesn't allow either.

We'd rather be upfront about that than ship a crippled version.

## Privacy

Nothing you download goes through us. The sessions you open on the platforms stay
in the app's private storage, on your device, and never leave it. No analytics, no
trackers, no account to create.

Apart from the platforms, the app only talks to two places:

- **This repository on GitHub**, to check for a new version. It's a public lookup:
  no account, no identifier, nothing you downloaded.
- **The DropBoss site**, only when you send a bug report. What goes: what you wrote,
  the link, the app and Android versions, the device model and the diagnostics of
  the last read — and the app shows you what goes along before sending.

## Found a bug?

Report it from the app itself, in **Settings → Report**. The report carries the
technical diagnostics of what happened, which is what makes a fix possible without
a round of questions.

You can also open an [issue](../../issues).

## Support the project

DropBoss is free and ad-free. What it needs is maintenance: platforms change their
sites constantly and break link reading. Just getting the app to find the right
photo on Threads took four fixes in a row.

If it's useful to you, a donation helps keep up with that.

**Pix (random key, Brazil):**

```
199c2eeb-fa9d-45e9-b607-0bef0429d389
```

There's no paid version, no locked feature, no ads. Donating unlocks nothing — it
just keeps the app current.

## Disclaimer

DropBoss is a tool. What you download, and what you do with it, is your
responsibility. Respect the rights of whoever published the content.
