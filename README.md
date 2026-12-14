# Nimbus Menu

A [Windhawk](https://windhawk.net) mod that replaces the Windows taskbar with a light dock, one per monitor, with its own Start menu.

**Site, with a demo you can try in the browser:** [nimbus.igoredm.com](https://nimbus.igoredm.com/)

![Dock and Start](https://raw.githubusercontent.com/igoredm/windhawk-mods/b8319aac0d112762c582a7a0b4778d6c1d72790a/start.png)

![Control center](https://raw.githubusercontent.com/igoredm/windhawk-mods/1635432cdfe302469b8963916e776999508ebee7/2.0-central.png)

## Install

1. Install [Windhawk](https://windhawk.net).
2. In Windhawk, open **Explore**, search for **Nimbus Menu** and click **Install**.

Nimbus has its own settings window: right-click the dock → **Settings**. The first time, a guided setup asks a few questions; you can change everything later in the settings. From 2.1 on, a setting that can differ per monitor shows **All ① ② ③** in its row: click a monitor's number to give it its own value.

## Versions

### 2.2.1: in review on Windhawk

- **Fix:** with the tray on, the bar could crash whenever the docks were rebuilt, at start or after a settings change (issue #7).

### 2.2.0: published

A clock panel with timer and Pomodoro, progress and media buttons on the dock, screen corners and quick notices.

- **Clock panel:** a timer of any length (type the minutes or use − and +), a stopwatch and Pomodoro with your own focus and break; up to three time zones. The dock's clock shows what's left.
- **Dock:** progress on app icons (downloads, copies); the app's buttons in window previews (play/pause, next), like the taskbar; previews peek at the window and show minimized ones too; folders and the Recycle Bin on the dock; change an app's icon.
- **Screen corners:** rest the mouse in a corner to open Start, the Center, Task view or the desktop (issue #2). Never in games or full screen.
- **Quick notices** above the dock: charger, Caps Lock, headphones, keyboard language, USB drive (Open and Eject). "Copy code" on notifications with a verification code.
- **Center:** keep awake (30 min, 2 h, until turned off); Game, Work and Call scenes (do not disturb, power and sound output at once, put back after). "Happening now" shows a running timer or download.
- **Tray icons:** *All* shows every one at once (issue #3). **Volume:** right-click for Windows' sound settings, mixer and Mute. **Shelf:** "Copied", the latest texts of Windows' clipboard history (off by default).
- **Apps open through Explorer**, as from the taskbar: a game opened from the dock no longer shows under Windhawk in Task Manager, and "Run as administrator" set in an app's Properties applies.
- **BatteryHub:** with it open, its devices show with nothing to turn on.
- **Fixes:** the Downloads tab also finds downloads on the Desktop and in each browser's folder; after a game changes the display mode, the Windows taskbar no longer takes up room under the dock; on Windhawk 1.x, shortcuts like Access's open and pinned Store apps show their icon (issue #6); a quick click in Start no longer becomes a drag; "Classic Windows panels" brings Control Panel back to the search.
- **Guided setup:** two new questions; "Only what's new" asks only what came after your last round.

### 2.1.0: Dec 3, 2026 (published on Windhawk)

Settings that follow your monitors, docks on any edge, screen layouts and downloads on the shelf.

- **Settings per monitor, in the row:** each setting that can differ per monitor has **All ① ② ③**. One click gives that monitor its own value right under the setting; click again to undo. Status items, tray icons and the Start button use the same grid: All, one cell per dock, Center, Start.
- **Which monitor is which:** a mini-map of your monitors with **Identify** on those pages; hovering a monitor's number shows it big on that monitor.
- **Docks on any edge:** bottom, top, left or right, per monitor. Each dock shows all apps, the open ones, the pinned ones or none.
- **Screen layouts:** save which monitors are on, the main one, where they sit and the resolution, and switch in one click from the dock, the Center or Start.
- **Download from a link:** drop or paste a link on the shelf. Direct files are fetched by Nimbus; videos and pictures from sites go through yt-dlp and gallery-dl, only if you turn that on and install them.
- **Sound:** an app's volume on one output only (complete panel); a Grid panel with every app on every output.
- **Dock:** unread notification count on app icons; each app's recent files and Run as administrator on right-click.
- **Hide only under a window:** auto-hide can wait for a window over the dock; with no window over it (on the desktop) it stays visible (Dock › Hiding › When to hide, also per monitor). Asked in the issues.
- **BatteryHub 2:** USB receivers' batteries are read from BatteryHub's notification-area icons; Nimbus no longer runs it.
- **Start:** the search does things (sums, units, open windows, lock, sleep, "timer 10m", notes, empty the Recycle Bin) and opens folders and Run commands (%appdata%, regedit, ms-settings:; start with `>` to run a command with arguments). The power menu says where to find safe mode in "Restart to advanced options".
- **Microphone and camera in use:** a dot on their icon; click it to see which app.
- **Tray icons pinned per dock.**
- **About and backup:** export the settings, a full backup, restore (with undo), back to defaults; What's new; a diagnostics log.
- **Guided setup** picks up where you stopped and asks before replacing per-monitor choices. The settings search finds monitors by name; Enter opens the first result.
- **Steadier:** if the bar crashes, Windows' taskbar comes back at once and Nimbus reopens; a dock that goes missing (also an auto-hide one that stops coming back) is made again.

![Settings, Dock page, with a monitor's own values under each setting](images/2.1-dock.jpg)

### 2.0.0: Nov 25, 2026 (published on Windhawk)

Adds the status area, a control center, a player and notifications of its own.

- **Status area:** clock and calendar, volume (with each app's own), network and Wi‑Fi, battery, keyboard language.
- **Control center:** do not disturb, Bluetooth, night light, shortcuts, each monitor's brightness, sound and power. Each item opens its full panel inside it.
- **Each item where you want it:** on the dock, in the control center, in Start, in several places at once, or off.
- **Player:** whatever any app is playing, with cover, controls and that app's volume. On the dock as cover and title, cover only, title only, bars that move with the sound, or an icon.
- **Nimbus notifications:** cards in the corner you choose and a list by time; Win+N can open it. 15 sounds (or the Windows one), one for alerts and one for reminders.
- **Tray:** the icons of background apps, behind one button, side by side, in a grid or a list. Middle-click pins, dragging reorders.
- **Bluetooth:** turn it on and off, paired devices with their battery, connect and disconnect headphones and speakers.
- **Devices:** battery of wireless headphones, mice and controllers, with a warning at 20% and 10%.
- **Notes, reminders and the shelf** (drop files on the dock to keep them for a while).
- **Smarter search:** ignores accents, finds by initials ("vsc" finds VS Code), forgives typos, knows nicknames ("cmd") and puts what you use most first.
- **Complete sound panel (optional):** the apps playing on the left and every output on the right. Drag an app onto an output to play it there too, from one output to another to move it, × to take it off one; pick the default output and the one for calls.
- **Its own settings window** with a live preview, and a **guided setup**.
- Keyboard in Start, power options with a confirmation, high contrast and reduced animations followed.

![Player](https://raw.githubusercontent.com/igoredm/windhawk-mods/1635432cdfe302469b8963916e776999508ebee7/2.0-player.png)

![Search with a typo](https://raw.githubusercontent.com/igoredm/windhawk-mods/1635432cdfe302469b8963916e776999508ebee7/2.0-busca.png)

![Complete sound panel](https://raw.githubusercontent.com/igoredm/windhawk-mods/9fce5f4a3e282a33e0cc07cf228b5584a243caa1/2.0-som.png)

![Guided setup](https://raw.githubusercontent.com/igoredm/windhawk-mods/1635432cdfe302469b8963916e776999508ebee7/2.0-guiado.png)

### 1.1.0: Nov 18, 2026 (published on Windhawk)

- A Downloads tab in Start, with the newest files from the internet.
- Text selection and Ctrl+A/C/X/V in the search box.
- Right-click on files: open, open file location, copy path. End task in the dock's app menu.
- A more reliable Windows key; apps like Steam pinned with the right program.
- Without Windows' transparency (or with battery saver on), the glass turns into a solid color.

### 1.0.0: Nov 15, 2026

- The dock (floating or full width, 4 looks, zoom, live previews) and its own Start, with app, file and settings search.
- The Windows key opens Nimbus' Start; Ctrl+Esc still opens the Windows one.
- Settings for each monitor.

## Help and suggestions

- **Something isn't working?** [Ask for help](../../issues/new?template=help.yml)
- **An idea to make it better?** [Suggest it](../../issues/new?template=suggestion.yml)

Before asking, take a look at the [open and closed issues](../../issues?q=is%3Aissue): someone may have had the same problem.

### Getting a log

A log shows what the mod was doing, and helps a lot with bugs.

1. In Windhawk, open **Nimbus Menu** → **Advanced** tab → **Debug logging**: turn it on.
2. Download [DebugView](https://learn.microsoft.com/sysinternals/downloads/debugview) (from Microsoft) and open it.
3. Do what causes the problem.
4. Copy the lines that have `nimbus-menu` and paste them in your issue.

Turn debug logging off again when you're done.

From 2.1 on, Nimbus also keeps a short log of its own (openings, docks, crashes, freezes; the last two days): **Settings → About and backup → Diagnostics → Open**.

## What it changes in Windows

With "Hide the Windows taskbar" on (the default), the whole Windows taskbar is hidden; from 2.0 on, Nimbus brings back its tray, clock and quick settings. A few of Nimbus' actions are Windows settings:

| What | When | How it comes back |
|---|---|---|
| The taskbar's own "Automatically hide the taskbar" option | While "Hide the Windows taskbar" is on, so the hidden taskbar doesn't reserve screen space | Your original choice is put back when the mod stops, on sign-out or shutdown, and at the next start after a crash. |
| Each app's "Show notification banners" switch (2.0) | Only if you turn on "Hide Windows' own banners" and confirm (off by default) | Every app's original value is saved first, and put back when the option goes off or the mod stops. |
| Night light, power plan, brightness, Bluetooth, Wi‑Fi, volume, keyboard language (2.0) | Only when you click them, like in Windows' quick settings | They're your choices, so they stay as you set them. |
| The default sound output, the one for calls, and each app's output (2.0, complete sound panel only, off by default) | Only when you drag an app or click Default or Calls. It uses the same parts of Windows its Sound settings use, which Microsoft doesn't document | Windows keeps them, as in Settings › Sound › Volume mixer. An app on a second output is a copy Nimbus plays while it runs. Going back to the simple panel puts it all back. |
| Which monitors are on, the main one, position and resolution (2.1, screen layouts) | Only when you apply a saved layout | Nimbus asks to keep it for 15 seconds; Windows saves it only when you click OK. Cancel, or no answer, puts the previous one back. |
| An app's volume on one output (2.1, complete sound panel) | Only when you change it | Windows keeps it per app, as in its volume mixer. |

**BatteryHub** (optional): [BatteryHub](https://github.com/ferloom/Wireless-Device-Battery-Monitor), installed and running separately, reads USB receivers that Windows doesn't. From 2.1, with its *Widget › Show as notification-area icons* on, Nimbus reads those icons' tooltips and shows the devices in its Devices panel. That option is in the menu of BatteryHub's widget, on the Windows taskbar: to reach it, turn off *Dock › Windows taskbar › Hide the Windows taskbar* for a moment. Nimbus' tray must be on. Nimbus doesn't run BatteryHub or talk to it (2.0 ran the original C++ one with `--json`; that one is gone from GitHub).

**Shelf downloads** (2.1): dropping a link on the shelf, or pasting one with Ctrl+V, downloads it at once (so a one-time sign-in or reset link gets used up). Direct links are a plain request with a browser user agent and no cookies; the only way to turn them off is to turn the shelf off. Downloads stay on the shelf until the mod stops.

**yt-dlp and gallery-dl** (2.1, optional, off by default): with downloads from sites turned on, Nimbus runs the copies you installed yourself to save a video or picture. It never downloads yt-dlp or gallery-dl.

**Explorer guard** (2.1): a small part inside Explorer checks the bar. If it crashes or freezes, it gives the Windows taskbar back at once, ends the bar and starts it again (at most three times in five minutes).

If the Windows taskbar ever stays hidden, turn the mod off or restart Explorer.

---

## Português

Mod do [Windhawk](https://windhawk.net) que troca a barra de tarefas do Windows por uma dock leve, uma por monitor, com Iniciar próprio.

**Site, com uma demonstração pra testar no navegador:** [nimbus.igoredm.com](https://nimbus.igoredm.com/)

### Instalar

1. Instale o [Windhawk](https://windhawk.net).
2. No Windhawk, abra **Explore** (Explorar), busque **Nimbus Menu** e clique em **Install**.

O Nimbus tem janela de ajustes própria: botão direito na dock → **Ajustes**. Na primeira vez, a configuração guiada faz umas perguntas; dá pra mudar tudo depois nos ajustes. A partir da 2.1, um ajuste que pode ser diferente em cada monitor mostra **Todos ① ② ③** na linha: clique no número de um monitor pra dar a ele um valor próprio.

### Versões

**2.2.1: em revisão no Windhawk**

- **Correção:** com a bandeja ligada, a barra podia cair sempre que as docks eram refeitas, ao abrir ou ao mudar um ajuste (issue #7).

**2.2.0: publicada**

Painel do relógio com timer e Pomodoro, progresso e botões de mídia na dock, cantos da tela e avisos rápidos.

- **Painel do relógio:** timer de qualquer tamanho (digite os minutos ou use − e +), cronômetro e Pomodoro com foco e pausa seus; até três fusos horários. O relógio da dock mostra quanto falta.
- **Dock:** progresso no ícone dos apps (downloads, cópias); os botões do app na prévia da janela (tocar/pausar, próxima), como na barra do Windows; a prévia espia a janela e mostra as minimizadas também; pastas e lixeira na dock; trocar o ícone de um app.
- **Cantos da tela:** pare o mouse num canto pra abrir o Iniciar, a Central, a Visão de tarefas ou a área de trabalho (issue #2). Nunca em jogos ou tela cheia.
- **Avisos rápidos** acima da dock: carregador, Caps Lock, fone, idioma do teclado, pendrive (Abrir e Ejetar). "Copiar código" nas notificações com código de verificação.
- **Central:** manter acordado (30 min, 2 h, até desligar); cenas Jogo, Trabalho e Call (não incomodar, energia e saída de som de uma vez, e voltam depois). "Acontecendo agora" mostra um timer ou download em andamento.
- **Ícones da bandeja:** *Todos* mostra todos de uma vez (issue #3). **Volume:** botão direito abre as configurações de som, o mixer e Mudo. **Prateleira:** "Copiados", os últimos textos do histórico da área de transferência do Windows (desligado por padrão).
- **Os apps abrem pelo Explorador**, como pela barra do Windows: um jogo aberto pela dock não aparece mais dentro do Windhawk no Gerenciador de Tarefas, e o "Executar como administrador" marcado nas Propriedades de um app vale.
- **BatteryHub:** com ele aberto, os aparelhos aparecem sem precisar ligar nada.
- **Correções:** a aba Baixados acha os downloads também na Área de Trabalho e na pasta de cada navegador; depois de um jogo trocar o modo da tela, a barra do Windows não ocupa mais espaço embaixo da dock; no Windhawk 1.x, atalhos como o do Access abrem e apps da Store fixados mostram o ícone (issue #6); um clique rápido no Iniciar não vira mais arrastar; "Painéis clássicos do Windows" devolve o Painel de Controle à busca.
- **Configuração guiada:** duas perguntas novas; "Só o que é novo" pergunta só o que veio depois da sua última rodada.

**2.1.0: 3 dez. 2026 (publicada no Windhawk)**

Ajustes que seguem os seus monitores, dock em qualquer borda, arranjos de telas e downloads na prateleira.

- **Ajustes por monitor, na linha:** cada ajuste que pode ser diferente em cada monitor tem **Todos ① ② ③**. Um clique dá ao monitor um valor próprio logo embaixo do ajuste; outro clique desfaz. Itens da área de status, ícones da bandeja e o botão Iniciar usam a mesma grade: Todas, uma casinha por dock, Central, Iniciar.
- **Qual monitor é qual:** um minimapa dos monitores com **Identificar** nessas páginas; passar o mouse no número de um monitor mostra ele grande naquele monitor.
- **Dock em qualquer borda:** embaixo, em cima, à esquerda ou à direita, por monitor. Cada dock mostra todos os apps, os abertos, os fixados ou nenhum.
- **Arranjos de telas:** guarde quais monitores ligam, qual é o principal, a posição e a resolução, e troque num clique pela dock, pela Central ou pelo Iniciar.
- **Baixar por link:** solte ou cole um link na prateleira. Arquivos diretos o Nimbus baixa; vídeos e imagens de sites vão pelo yt-dlp e pelo gallery-dl, só se você ligar e instalar.
- **Som:** o volume de um app numa saída só (painel completo); painel Grade com cada app em cada saída.
- **Dock:** número de notificações não lidas no ícone dos apps; arquivos recentes e Executar como administrador no botão direito.
- **Esconder só com janela por cima:** esconder sozinha pode esperar uma janela por cima da dock; sem janela por cima (na área de trabalho), ela fica à mostra (Dock › Esconder › Quando esconder, também por monitor). Pedido nas issues.
- **BatteryHub 2:** as baterias dos receptores USB são lidas dos ícones do BatteryHub na bandeja; o Nimbus não abre mais ele.
- **Iniciar:** a busca faz coisas (contas, unidades, janelas abertas, bloquear, suspender, "timer 10m", notas, esvaziar a lixeira) e abre pastas e comandos do Executar (%appdata%, regedit, ms-settings:; comece com `>` pra rodar um comando com argumentos). O menu de energia diz onde achar o modo de segurança em "Reiniciar nas opções avançadas".
- **Microfone e câmera em uso:** um ponto no ícone deles; clique pra ver qual app.
- **Bandeja fixada por dock.**
- **Sobre e backup:** exportar os ajustes, backup completo, restaurar (com desfazer), voltar ao padrão; Novidades; um registro de diagnóstico.
- **Configuração guiada** continua de onde você parou e pergunta antes de trocar escolhas por monitor. A busca nos ajustes acha monitores pelo nome; Enter abre o primeiro resultado.
- **Mais firme:** se a barra cair, a do Windows volta na hora e o Nimbus reabre; uma dock que some (também a que esconde sozinha e para de voltar) é refeita.

**2.0.0: 25 nov. 2026 (publicada no Windhawk)**

Traz a área de status, uma central de controle, um player e notificações próprias.

- **Área de status:** relógio e calendário, volume (com o de cada app), rede e Wi‑Fi, bateria, idioma do teclado.
- **Central de controle:** não perturbe, Bluetooth, luz noturna, atalhos, brilho de cada monitor, som e energia. Cada item abre o painel completo dentro dela.
- **Cada item onde você quiser:** na dock, na central, no Iniciar, em vários lugares ao mesmo tempo, ou desligado.
- **Player:** o que qualquer app estiver tocando, com capa, controles e o volume do app. Na dock como capa e título, só capa, só título, barras que dançam com o som, ou ícone.
- **Notificações do Nimbus:** cartões no canto que você escolher e uma lista por horário; Win+N pode abrir. 15 sons (ou o do Windows), um pros avisos e outro pros lembretes.
- **Bandeja:** os ícones dos apps em segundo plano, num botão, lado a lado, em grade ou lista. Botão do meio fixa, arrastar reordena.
- **Bluetooth:** ligar e desligar, aparelhos pareados com bateria, conectar e desconectar fones e caixas.
- **Aparelhos:** bateria de fones, mouses e controles sem fio, com aviso em 20% e 10%.
- **Notas, lembretes e a prateleira** (solte arquivos na dock pra guardar por um tempo).
- **Busca mais esperta:** ignora acentos, acha por iniciais ("vsc" acha o VS Code), perdoa erro de digitação, conhece apelidos ("cmd") e põe o que você mais usa primeiro.
- **Painel de som completo (opcional):** os apps tocando à esquerda e todas as saídas à direita. Arraste um app pra uma saída pra tocar nela também, de uma saída pra outra pra trocar, × pra tirar de uma; escolha a saída padrão e a das chamadas.
- **Janela de ajustes própria** com prévia ao vivo, e **modo guiado**.
- Teclado no Iniciar, opções de energia com confirmação, alto contraste e "reduzir animações" do Windows respeitados.

**1.1.0: 18 nov. 2026 (publicada no Windhawk)**

- Aba Baixados no Iniciar, com os arquivos mais novos vindos da internet.
- Seleção de texto e Ctrl+A/C/X/V na busca.
- Botão direito em arquivos: abrir, abrir o local, copiar caminho. Finalizar tarefa no menu dos apps da dock.
- Tecla Windows mais confiável; apps como a Steam fixados com o programa certo.
- Sem a transparência do Windows (ou com a economia de bateria ligada), o vidro vira cor sólida.

**1.0.0: 15 nov. 2026**

- A dock (flutuante ou barra inteira, 4 visuais, zoom, prévias ao vivo) e o Iniciar próprio, com busca de apps, arquivos e configurações.
- A tecla Windows abre o Iniciar do Nimbus; Ctrl+Esc continua abrindo o do Windows.
- Ajustes por monitor.

### Ajuda e sugestões

- **Algo não está funcionando?** [Peça ajuda](../../issues/new?template=help.yml)
- **Uma ideia pra melhorar?** [Mande a sugestão](../../issues/new?template=suggestion.yml)

Antes de pedir, dê uma olhada nos [pedidos abertos e fechados](../../issues?q=is%3Aissue): alguém pode ter tido o mesmo problema.

### Como pegar o log

O log mostra o que o mod estava fazendo e ajuda muito a achar bugs.

1. No Windhawk, abra o **Nimbus Menu** → aba **Advanced** → **Debug logging**: ligue.
2. Baixe o [DebugView](https://learn.microsoft.com/sysinternals/downloads/debugview) (da Microsoft) e abra.
3. Faça o que causa o problema.
4. Copie as linhas que têm `nimbus-menu` e cole no seu pedido.

Depois desligue o debug logging de novo.

A partir da 2.1, o Nimbus também guarda um registro próprio curto (aberturas, docks, quedas, travadas; os últimos dois dias): **Ajustes → Sobre e backup → Diagnóstico → Abrir**.

### O que muda no Windows

Com "Esconder a barra do Windows" ligado (o padrão), a barra do Windows some inteira; a partir da 2.0, o Nimbus traz de volta a bandeja, o relógio e as configurações rápidas. Algumas ações do Nimbus são configurações do Windows:

| O quê | Quando | Como volta |
|---|---|---|
| A opção "Ocultar automaticamente a barra de tarefas" do próprio Windows | Enquanto "Esconder a barra do Windows" estiver ligado, pra barra escondida não reservar espaço | A sua escolha original volta quando o mod para, ao sair da conta ou desligar, e no próximo início depois de um travamento. |
| O botão "Mostrar faixas de notificação" de cada app (2.0) | Só se você ligar "Esconder os avisos do Windows" e confirmar (desligado por padrão) | O valor original de cada app é salvo antes, e volta quando a opção é desligada ou o mod para. |
| Luz noturna, plano de energia, brilho, Bluetooth, Wi‑Fi, volume, idioma do teclado (2.0) | Só quando você clica, como nas configurações rápidas do Windows | São escolhas suas e ficam como você deixou. |
| A saída de som padrão, a das chamadas e a de cada app (2.0, só no painel de som completo, desligado por padrão) | Só quando você arrasta um app ou clica em Padrão ou Chamadas. Usa as mesmas partes do Windows que as Configurações de som usam, que a Microsoft não documenta | O Windows guarda, como em Configurações › Som › Mixer de volume. Um app numa segunda saída é uma cópia que o Nimbus toca enquanto roda. Voltar pro painel simples desfaz tudo. |
| Quais monitores ligam, o principal, a posição e a resolução (2.1, arranjos de telas) | Só quando você aplica um arranjo salvo | O Nimbus pergunta se mantém por 15 segundos; o Windows só grava quando você clica em OK. Cancelar, ou não responder, volta o anterior. |
| O volume de um app numa saída (2.1, painel de som completo) | Só quando você muda | O Windows guarda por app, como no mixer de volume. |

**BatteryHub** (opcional): o [BatteryHub](https://github.com/ferloom/Wireless-Device-Battery-Monitor), instalado e aberto à parte, lê receptores USB que o Windows não lê. A partir da 2.1, com o *Widget › Mostrar como ícones da área de notificação* dele ligado, o Nimbus lê as dicas desses ícones e mostra os aparelhos no painel Aparelhos. Essa opção fica no menu do widget do BatteryHub, na barra do Windows: para alcançar, desligue por um momento *Dock › Barra do Windows › Esconder a barra do Windows*. A Bandeja do Nimbus precisa estar ligada. O Nimbus não abre o BatteryHub nem conversa com ele (a 2.0 rodava o original em C++ com `--json`; esse saiu do GitHub).

**Downloads da prateleira** (2.1): soltar um link na prateleira, ou colar com Ctrl+V, já baixa na hora (então um link de uso único, de login ou de troca de senha, é gasto). Links diretos são um pedido simples com o agente de um navegador e sem cookies; o único jeito de desligar é desligar a prateleira. Os downloads ficam na prateleira até o mod parar.

**yt-dlp e gallery-dl** (2.1, opcionais, desligados por padrão): com os downloads de sites ligados, o Nimbus roda as cópias que você mesmo instalou pra salvar um vídeo ou imagem. Ele nunca baixa o yt-dlp nem o gallery-dl.

**Guarda no Explorador** (2.1): uma parte pequena dentro do Explorador vigia a barra. Se ela cair ou travar, devolve a barra do Windows na hora, fecha a barra e abre de novo (no máximo três vezes em cinco minutos).

Se a barra do Windows ficar escondida, desligue o mod ou reinicie o Explorador.
