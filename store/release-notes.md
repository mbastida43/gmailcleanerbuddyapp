# Notas de versão — Play Console

Texto do campo **"Novidades desta versão"** (Play Console → Versões → a versão →
Notas da versão). Limite do Google: **500 caracteres por idioma**. Os 7 idiomas
são os mesmos da ficha; a Play mostra o do idioma padrão a quem não tem tradução.

Uma seção por versão, a mais nova em cima.

---

## 1.17 (versionCode 18)

Resposta ao aviso da Play de **falsificação de identidade** (prazo 30/11/2026): o app passa a se
chamar **Inbox Cleaner Buddy**, sem "Gmail" no nome, e o logo da tela inicial deixa de ser o "G"
nas cores do Google e vira o ícone próprio (envelope + vassoura). O pacote
`com.mbastida.gmailcleanerbuddy` não muda.

### 🇧🇷 Português (pt-BR)
```
O app agora se chama Inbox Cleaner Buddy e ganhou logo próprio. Nada muda no funcionamento: ele continua funcionando com a sua conta Gmail do mesmo jeito. App independente, sem vínculo com o Google.
```

### 🇺🇸 English (en-US)
```
The app is now called Inbox Cleaner Buddy and has its own logo. Nothing else changes: it still works with your Gmail account the same way. Independent app, not affiliated with Google.
```

---

## 1.16 (versionCode 17)

O que o testador percebe: nada, a não ser que toque em **Sair** — aí a próxima análise volta a
ser lenta como a primeira. Privacidade: o cache da análise (remetente e tamanho de cada
mensagem, mais o endereço da conta) agora é apagado no Sair e não vai mais para o backup do
Android (`allowBackup="false"`). Se a 1.15 não chegou a subir, use estas notas como as da
primeira versão.

### 🇧🇷 Português (pt-BR)
```
Primeira versão de teste. A análise lê cada e-mail da caixa e conta com precisão quantos cada remetente enviou. As próximas análises são rápidas porque o app guarda no aparelho só o remetente e o tamanho de cada mensagem. Esses dados nunca saem do celular, nem no backup, e são apagados quando você toca em Sair.
```

### 🇺🇸 English (en-US)
```
First test release. The analysis reads every email in your inbox and counts exactly how many each sender sent. Later scans are fast because the app keeps only each message's sender and size on your phone. That data never leaves the device, not even in backups, and is erased when you tap Sign out.
```

---

## 1.15 (versionCode 16)

O que o testador percebe: nada na tela. O plugin de login deixou de embutir o SDK do Facebook
(que o app nunca usou) e, com ele, a permissão de ID de publicidade — a Play declara "sem ID de
publicidade" e "nenhuma coleta de dados". O app ficou ~1 MB menor. Primeira versão do teste
fechado: as notas abaixo resumem também o que veio na 1.14.

### 🇧🇷 Português (pt-BR)
```
Primeira versão de teste. A análise lê cada e-mail da caixa e conta com precisão quantos cada remetente enviou. Numa primeira leitura longa, o acesso é renovado sozinho, sem pedir a conta de novo, e a tela fica acesa até terminar. O app não usa ID de publicidade e ficou menor.
```

### 🇺🇸 English (en-US)
```
First test release. The analysis reads every email in your inbox and counts exactly how many each sender sent. During a long first read, access renews by itself without asking for your account again, and the screen stays on until it finishes. The app does not use an advertising ID and is now smaller.
```

---

## 1.14 (versionCode 15)

O que o testador percebe: na primeira análise que passa de 1 hora, o app não pede mais para
escolher a conta de novo. Na 1.12/1.13 a renovação do token passava pelo seletor de contas do
Android, que abria a lista a cada hora quando havia mais de uma conta Google no aparelho (ou
logo depois de um Sair). Agora o token novo é pedido direto para a conta já conectada, sem
tela. Leitura, contagem, tela acesa e pausa iguais à 1.13.

### 🇧🇷 Português (pt-BR)
```
Quem já entrou com a conta não precisa mais entrar de novo durante a primeira análise. Antes, numa leitura com mais de 1 hora, o app podia abrir a lista de contas do Google para você escolher a mesma conta outra vez. Agora o acesso é renovado sozinho, sem nenhuma tela, até a leitura terminar.
```

### 🇺🇸 English (en-US)
```
Once you sign in, you no longer have to sign in again during the first analysis. Before, in a read lasting more than 1 hour, the app could open the Google account list for you to pick the same account again. Now access renews by itself, with no screen at all, until the read finishes.
```

### 🇪🇸 Español (es)
```
Si ya iniciaste sesión, no tendrás que volver a hacerlo durante el primer análisis. Antes, en una lectura de más de 1 hora, la app podía abrir la lista de cuentas de Google para que eligieras la misma cuenta otra vez. Ahora el acceso se renueva solo, sin ninguna pantalla, hasta que termina la lectura.
```

### 🇫🇷 Français (fr)
```
Une fois connecté, vous n'avez plus à vous reconnecter pendant la première analyse. Avant, lors d'une lecture de plus d'1 heure, l'app pouvait ouvrir la liste des comptes Google pour que vous choisissiez à nouveau le même compte. Désormais l'accès se renouvelle tout seul, sans aucun écran, jusqu'à la fin de la lecture.
```

### 🇮🇹 Italiano (it-IT)
```
Dopo aver effettuato l'accesso, non devi più accedere di nuovo durante la prima analisi. Prima, in una lettura di oltre 1 ora, l'app poteva aprire l'elenco degli account Google per farti scegliere di nuovo lo stesso account. Ora l'accesso si rinnova da solo, senza nessuna schermata, fino alla fine della lettura.
```

### 🇷🇺 Русский (ru-RU)
```
После входа в аккаунт больше не нужно входить снова во время первого анализа. Раньше при чтении дольше 1 часа приложение могло открыть список аккаунтов Google, чтобы вы снова выбрали тот же аккаунт. Теперь доступ обновляется сам, без каких-либо экранов, до конца чтения.
```

### 🇨🇳 中文 (zh-CN)
```
登录账号后，首次分析期间无需再次登录。以前，读取超过 1 小时时，应用可能会弹出 Google 账号列表，让你再次选择同一个账号。现在访问权限会自动续期，不弹出任何界面，直到读取完成。
```

---

## 1.13 (versionCode 14)

O que o testador percebe: a primeira análise não cai mais com "sessão expirada" quando a tela
do celular apaga. Durante a análise e a limpeza a tela fica acesa sozinha; se o usuário apagar
a tela ou sair do app, a leitura pausa e continua de onde parou ao voltar. Queda de rede no
meio repete o pedido em vez de perder e-mail. Leitura e contagem iguais à 1.12.

### 🇧🇷 Português (pt-BR)
```
A primeira análise não cai mais com "sessão expirada" quando a tela do celular apaga. Durante a análise e a limpeza, a tela fica acesa sozinha. Se você apagar a tela ou sair do app, a leitura pausa e continua de onde parou quando você volta. Se a internet cair por um instante, o app tenta de novo sem perder nenhum e-mail.
```

### 🇺🇸 English (en-US)
```
The first analysis no longer stops with "session expired" when the phone screen turns off. During analysis and cleaning, the screen stays on by itself. If you turn the screen off or leave the app, reading pauses and resumes where it stopped when you come back. If the internet drops for a moment, the app retries without losing any email.
```

### 🇪🇸 Español (es)
```
El primer análisis ya no se corta con "sesión expirada" cuando se apaga la pantalla del móvil. Durante el análisis y la limpieza, la pantalla se mantiene encendida sola. Si apagas la pantalla o sales de la app, la lectura se pausa y continúa donde se quedó al volver. Si internet se cae un momento, la app reintenta sin perder ningún correo.
```

### 🇫🇷 Français (fr)
```
La première analyse ne s'arrête plus sur « session expirée » quand l'écran du téléphone s'éteint. Pendant l'analyse et le nettoyage, l'écran reste allumé tout seul. Si vous éteignez l'écran ou quittez l'app, la lecture se met en pause et reprend là où elle s'était arrêtée à votre retour. Si internet coupe un instant, l'app réessaie sans perdre aucun e-mail.
```

### 🇮🇹 Italiano (it-IT)
```
La prima analisi non si interrompe più con "sessione scaduta" quando lo schermo del telefono si spegne. Durante l'analisi e la pulizia lo schermo resta acceso da solo. Se spegni lo schermo o esci dall'app, la lettura si mette in pausa e riprende da dove si era fermata quando torni. Se internet cade per un attimo, l'app riprova senza perdere nessuna email.
```

### 🇷🇺 Русский (ru-RU)
```
Первый анализ больше не обрывается с «сессия истекла», когда гаснет экран телефона. Во время анализа и очистки экран остаётся включённым сам. Если вы выключите экран или выйдете из приложения, чтение встанет на паузу и продолжится с того же места, когда вы вернётесь. Если интернет пропадёт на мгновение, приложение повторит запрос без потери писем.
```

### 🇨🇳 中文 (zh-CN)
```
手机屏幕熄灭时，首次分析不会再因"会话已过期"而中断。分析和清理期间，屏幕会自动保持常亮。如果你关闭屏幕或离开应用，读取会暂停，回来后从中断处继续。网络短暂中断时，应用会自动重试，不会丢失任何邮件。
```

---

## 1.12 (versionCode 13)

O que o testador percebe: a primeira análise de uma caixa grande não cai mais com "sessão
expirada" depois de 1 hora. O token do Google vence em 1 hora; o app agora renova em silêncio
(sem tela de login) e repete o pedido que falhou, sem perder e-mail lido. Leitura, contagem,
proteção da própria conta e aviso de primeira leitura iguais à 1.11.

### 🇧🇷 Português (pt-BR)
```
A primeira análise de uma caixa grande não cai mais no meio. O acesso ao Google dura 1 hora, e a leitura de uma caixa grande pode passar disso: antes, a sessão expirava e tudo o que já tinha sido lido se perdia. Agora o app renova o acesso sozinho, sem pedir login de novo, e a leitura continua de onde estava.
```

### 🇺🇸 English (en-US)
```
The first analysis of a large mailbox no longer drops halfway. Google access lasts 1 hour, and reading a large mailbox can take longer: before, the session expired and everything already read was lost. Now the app renews access on its own, without asking you to sign in again, and reading continues where it was.
```

### 🇪🇸 Español (es)
```
El primer análisis de un buzón grande ya no se corta a mitad. El acceso a Google dura 1 hora y leer un buzón grande puede tardar más: antes la sesión caducaba y se perdía todo lo leído. Ahora la app renueva el acceso sola, sin pedir que inicies sesión de nuevo, y la lectura sigue donde estaba.
```

### 🇫🇷 Français (fr)
```
La première analyse d'une grande boîte ne s'interrompt plus en cours de route. L'accès Google dure 1 heure et la lecture d'une grande boîte peut prendre plus longtemps : avant, la session expirait et tout ce qui avait été lu était perdu. Désormais l'app renouvelle l'accès toute seule, sans nouvelle connexion, et la lecture reprend là où elle en était.
```

### 🇮🇹 Italiano (it-IT)
```
La prima analisi di una casella grande non si interrompe più a metà. L'accesso a Google dura 1 ora e leggere una casella grande può richiedere di più: prima la sessione scadeva e tutto ciò che era già stato letto andava perso. Ora l'app rinnova l'accesso da sola, senza chiederti di accedere di nuovo, e la lettura continua da dove era.
```

### 🇷🇺 Русский (ru-RU)
```
Первый анализ большого ящика больше не обрывается на середине. Доступ к Google действует 1 час, а чтение большого ящика может длиться дольше: раньше сессия истекала, и всё прочитанное терялось. Теперь приложение само продлевает доступ, без повторного входа, и чтение продолжается с того же места.
```

### 🇨🇳 中文 (zh-CN)
```
大邮箱的首次分析不会再中途中断。Google 访问权限的有效期为 1 小时，而读取大邮箱可能需要更久：以前会话过期后，已读取的内容会全部丢失。现在应用会自动续期访问权限，无需重新登录，读取会从中断处继续。
```

---

## 1.11 (versionCode 12)

O que o testador percebe: na primeira análise, embaixo de "Lendo emails… xx%", um aviso
pede paciência e diz que as próximas usarão cache. Só aparece quando o cache da conta está
vazio; da segunda análise em diante, não. Leitura e contagem iguais à 1.10.

### 🇧🇷 Português (pt-BR)
```
Na primeira análise, embaixo do percentual, aparece o aviso "Primeira leitura, tenha paciência! As próximas usarão cache!". A primeira leitura percorre a caixa inteira e leva alguns minutos; as seguintes só leem o que chegou depois e terminam em segundos.
```

### 🇺🇸 English (en-US)
```
On the first analysis, a note appears under the percentage: "First read, please be patient! The next ones will use the cache!". The first read goes through the whole mailbox and takes a few minutes; later ones only read what arrived since and finish in seconds.
```

### 🇪🇸 Español (es)
```
En el primer análisis aparece, debajo del porcentaje, el aviso "¡Primera lectura, ten paciencia! ¡Las próximas usarán caché!". La primera lectura recorre todo el buzón y tarda unos minutos; las siguientes solo leen lo nuevo y terminan en segundos.
```

### 🇫🇷 Français (fr)
```
Lors de la première analyse, un message s'affiche sous le pourcentage : « Première lecture, soyez patient ! Les suivantes utiliseront le cache ! ». La première lecture parcourt toute la boîte et prend quelques minutes ; les suivantes ne lisent que les nouveautés et se terminent en quelques secondes.
```

### 🇮🇹 Italiano (it-IT)
```
Alla prima analisi, sotto la percentuale, compare l'avviso "Prima lettura, abbi pazienza! Le prossime useranno la cache!". La prima lettura percorre tutta la casella e richiede qualche minuto; le successive leggono solo le novità e finiscono in pochi secondi.
```

### 🇷🇺 Русский (ru-RU)
```
При первом анализе под процентом появляется подсказка «Первое чтение — наберитесь терпения! Следующие будут использовать кэш!». Первое чтение проходит весь ящик и занимает несколько минут; следующие читают только новое и завершаются за секунды.
```

### 🇨🇳 中文 (zh-CN)
```
首次分析时，百分比下方会显示提示：“首次读取，请耐心等待！之后将使用缓存！”。首次读取会遍历整个邮箱，需要几分钟；之后只读取新到的邮件，几秒即可完成。
```

---

## 1.10 (versionCode 11)

O que o testador percebe: a própria conta está sempre na lista, com cadeado e o botão
desabilitado, mesmo fora do top 10 ou em outra forma do endereço Gmail. A 1.9
(leitura por conversa) foi revertida por ficar mais lenta na prática; esta versão
lê como a 1.8, e-mail por e-mail. versionCode 11 instala por cima da 1.9.

### 🇧🇷 Português (pt-BR)
```
A sua própria conta agora aparece sempre na lista, com cadeado e o botão de limpar desativado — mesmo fora dos 10 maiores. Ela é reconhecida em qualquer forma do endereço Gmail: com ou sem pontos, com +sufixo ou googlemail.com.

A leitura volta ao ritmo da 1.8: cada e-mail continua lido e contado um por um.
```

### 🇺🇸 English (en-US)
```
Your own account now always appears in the list, with a lock and the clean button disabled — even outside the top 10. It is recognized in any form of the Gmail address: with or without dots, with a +suffix or googlemail.com.

Reading is back to the 1.8 pace: every email is still read and counted one by one.
```

### 🇪🇸 Español (es)
```
Tu propia cuenta ahora aparece siempre en la lista, con candado y el botón de limpiar desactivado, incluso fuera de los 10 primeros. Se reconoce en cualquier forma de la dirección de Gmail: con o sin puntos, con +sufijo o googlemail.com.

La lectura vuelve al ritmo de la 1.8: cada correo se sigue leyendo y contando uno por uno.
```

### 🇫🇷 Français (fr)
```
Votre propre compte apparaît désormais toujours dans la liste, avec un cadenas et le bouton de nettoyage désactivé — même hors du top 10. Il est reconnu sous toutes les formes de l'adresse Gmail : avec ou sans points, avec +suffixe ou googlemail.com.

La lecture revient au rythme de la 1.8 : chaque e-mail est toujours lu et compté un par un.
```

### 🇮🇹 Italiano (it-IT)
```
Il tuo account ora appare sempre nell'elenco, con il lucchetto e il pulsante di pulizia disattivato, anche fuori dai primi 10. Viene riconosciuto in ogni forma dell'indirizzo Gmail: con o senza punti, con +suffisso o googlemail.com.

La lettura torna al ritmo della 1.8: ogni email viene ancora letta e contata una per una.
```

### 🇷🇺 Русский (ru-RU)
```
Ваш собственный аккаунт теперь всегда виден в списке — с замком и отключённой кнопкой очистки, даже вне первой десятки. Он распознаётся в любой форме адреса Gmail: с точками или без, с +суффиксом или googlemail.com.

Чтение вернулось к темпу версии 1.8: каждое письмо по-прежнему читается и считается по одному.
```

### 🇨🇳 中文 (zh-CN)
```
您自己的账户现在始终显示在列表中，带有锁图标，清理按钮处于禁用状态——即使不在前 10 名之内。Gmail 地址的任何写法都能识别：带或不带点号、带 +后缀或 googlemail.com。

读取速度恢复到 1.8 的节奏：每封邮件仍逐封读取和计数。
```

---

## 1.8 (versionCode 9)

O que o testador percebe: os números finalmente batem com a busca do Gmail, e a
primeira análise ficou bem mais lenta. As duas coisas são a mesma mudança. A
análise amostrava 1000 mensagens para descobrir os remetentes — quem não caía na
amostra não existia na tela, e a contagem exata por busca que rodava por cima
nunca resgata um remetente que nunca foi descoberto. Agora o app lê o cabeçalho
de cada e-mail da conta, um por um, e por isso a primeira análise leva minutos
numa caixa grande. A nota diz isso de frente: esconder a troca faria o testador
achar que travou. Da segunda análise em diante o app só lê o que chegou depois
da anterior, então volta a levar segundos — e depois de uma limpeza, nada.

Confira com o testador: pegar o primeiro remetente da lista, colar
`from:"<endereço>" in:anywhere -in:trash` na busca do Gmail (com "Visualização de
conversa" DESATIVADA) e ver o mesmo número. Era essa comparação que falhava.

### 🇧🇷 Português (pt-BR)
```
Os números da tela agora batem com o Gmail. A análise deixou de estimar por amostra: lê cada e-mail da conta, um por um, então a contagem e o tamanho de cada remetente são exatos e a soma fecha com o total da caixa.

Em troca, a primeira análise leva alguns minutos. As seguintes levam segundos — o app guarda o que já leu e só olha o que chegou depois.
```

### 🇺🇸 English (en-US)
```
The numbers on screen now match Gmail. The analysis no longer estimates from a sample: it reads every email in your account, one by one, so each sender's count and size are exact and they add up to the mailbox total.

In exchange, the first analysis takes a few minutes. Later ones take seconds — the app remembers what it already read and only looks at what arrived since.
```

### 🇪🇸 Español (es)
```
Los números de la pantalla ya coinciden con Gmail. El análisis dejó de estimar por muestra: lee cada correo de la cuenta, uno por uno, así que el recuento y el tamaño de cada remitente son exactos y la suma cuadra con el total del buzón.

A cambio, el primer análisis tarda unos minutos. Los siguientes tardan segundos: la app recuerda lo que ya leyó y solo mira lo que llegó después.
```

### 🇫🇷 Français (fr)
```
Les chiffres affichés correspondent enfin à Gmail. L'analyse n'estime plus à partir d'un échantillon : elle lit chaque e-mail du compte, un par un, donc le total et la taille de chaque expéditeur sont exacts et leur somme correspond au total de la boîte.

En contrepartie, la première analyse prend quelques minutes. Les suivantes durent quelques secondes : l'app retient ce qu'elle a déjà lu.
```

### 🇮🇹 Italiano (it-IT)
```
I numeri a schermo ora coincidono con Gmail. L'analisi non stima più da un campione: legge ogni email dell'account, una per una, quindi il conteggio e la dimensione di ogni mittente sono esatti e la somma corrisponde al totale della casella.

In cambio, la prima analisi richiede alcuni minuti. Le successive durano secondi: l'app ricorda ciò che ha già letto.
```

### 🇷🇺 Русский (ru-RU)
```
Числа на экране теперь совпадают с Gmail. Анализ больше не оценивает по выборке: он читает каждое письмо аккаунта, по одному, поэтому счётчик и размер каждого отправителя точны, а их сумма совпадает с общим числом писем в ящике.

Взамен первый анализ занимает несколько минут. Следующие — секунды: приложение помнит прочитанное и смотрит только то, что пришло после.
```

### 🇨🇳 中文 (zh-CN)
```
屏幕上的数字现在与 Gmail 一致。分析不再按抽样估算：它会逐封读取账户中的每一封邮件，因此每位发件人的数量和大小都是精确值，相加正好等于邮箱总数。

代价是首次分析需要几分钟。之后的分析只需几秒——应用会记住已读取的内容，只查看此后新到的邮件。
```

---

## 1.7 (versionCode 8)

O que o testador percebe: dois números que já existiam na tela ficam mais honestos, não
novos. O tamanho por remetente estava preso ao que caiu na amostra de até 1000 mensagens e
nunca era corrigido quando a contagem exata mostrava um total maior — para um remetente com
milhares de e-mails e poucos na amostra, o tamanho na tela podia ficar bem abaixo do real. O
"Remetentes únicos" também mostrava o descoberto na amostra como se fosse o total da caixa;
agora ganha o mesmo "+" que os e-mails totais já usavam quando é piso, não total.

### 🇧🇷 Português (pt-BR)
```
O tamanho ao lado de cada remetente agora acompanha a contagem exata: antes ficava preso ao que caiu na amostra de análise, e podia mostrar bem menos do que o remetente realmente ocupa.

O número de remetentes únicos também ganhou um "+" quando é piso — descoberto na amostra, não o total real da caixa — o mesmo aviso que os e-mails totais já tinham.
```

### 🇺🇸 English (en-US)
```
The size next to each sender now tracks the exact count: it used to be stuck to whatever landed in the analysis sample, and could show far less than the sender actually takes up.

Unique senders also gets a "+" when it's a floor — found in the sample, not the mailbox's real total — the same warning total emails already had.
```

### 🇪🇸 Español (es)
```
El tamaño junto a cada remitente ahora sigue el recuento exacto: antes quedaba atado a lo que caía en la muestra del análisis, y podía mostrar mucho menos de lo que el remitente realmente ocupa.

Remitentes únicos también gana un "+" cuando es un piso — descubierto en la muestra, no el total real del buzón — el mismo aviso que ya tenían los correos totales.
```

### 🇫🇷 Français (fr)
```
La taille à côté de chaque expéditeur suit désormais le comptage exact : avant, elle restait bloquée sur ce qui tombait dans l'échantillon d'analyse et pouvait afficher bien moins que ce que l'expéditeur occupe réellement.

Le nombre d'expéditeurs uniques reçoit aussi un « + » quand c'est un plancher — découvert dans l'échantillon, pas le total réel de la boîte — le même avertissement que les e-mails totaux avaient déjà.
```

### 🇮🇹 Italiano (it-IT)
```
La dimensione accanto a ogni mittente ora segue il conteggio esatto: prima restava legata a quanto cadeva nel campione di analisi e poteva mostrare molto meno di quanto il mittente occupi davvero.

Anche i mittenti unici ricevono un "+" quando è un minimo — scoperto nel campione, non il totale reale della casella — lo stesso avviso che le email totali già avevano.
```

### 🇷🇺 Русский (ru-RU)
```
Размер рядом с каждым отправителем теперь соответствует точному подсчёту: раньше он был привязан только к тому, что попало в выборку анализа, и мог показывать намного меньше, чем отправитель занимает на самом деле.

Число уникальных отправителей тоже получает «+», когда это нижняя граница — найдено в выборке, а не реальный итог ящика — то же предупреждение, что уже было у общего числа писем.
```

### 🇨🇳 中文 (zh-CN)
```
每个发件人旁边的大小现在会跟随精确统计：以前它只统计落入分析抽样的部分，可能远低于该发件人实际占用的空间。

当"独立发件人"只是抽样中发现的下限、并非邮箱真实总数时，现在也会像邮件总数一样加上"+"提示。
```

---

## 1.6 (versionCode 7)

O que o testador percebe: a espera continua a mesma, mas parou de parecer
travamento. A demora foi a reclamação nº 1 prevista para o 1.4 — esta versão não
a encurta, mostra o que está acontecendo enquanto ela dura. Por isso a nota fala
de número na tela, não de velocidade: prometer rapidez aqui seria mentira.

> O `versionCode 6` / `1.5` chegou a ser gerado e nunca subiu. A tela dele tinha
> DOIS números em fases diferentes; virou um percentual único antes de qualquer
> testador ver. Nota de versão descreve o que o usuário recebe, e ninguém
> recebeu o 1.5 — por isso a seção foi reescrita no lugar, não duplicada.

Nenhum idioma promete precisão que não existe na fase de varredura: o percentual
dela vem do teto da varredura, não de um total conhecido, e isso não é dito ao
usuário porque para ele o número é um só, de 0 a 100.

### 🇧🇷 Português (pt-BR)
```
A espera agora tem um número só: de 0% a 100%, do começo ao fim da análise. Antes eram três contadores em sequência, e cada troca parecia recomeço. Nas pausas o texto vira "Aguarde" e o número segura onde está.

A análise não ficou mais rápida — ela varre a caixa inteira de propósito. O que mudou é dar para ver que ela está andando.

A contagem por remetente também foi corrigida: faltavam e-mails reenviados dentro de uma mesma conversa.
```

### 🇺🇸 English (en-US)
```
The wait now has a single number: 0% to 100%, from the start of the analysis to the end. There used to be three counters in a row, and every switch looked like a restart. During pauses the text says "Please wait" and the number holds.

The analysis is not faster — it scans your whole mailbox on purpose. What changed is that you can see it moving.

Per-sender counting was fixed too: resent emails inside the same conversation were being missed.
```

### 🇪🇸 Español (es)
```
La espera ahora tiene un solo número: de 0% a 100%, del inicio al final del análisis. Antes eran tres contadores seguidos y cada cambio parecía un reinicio. En las pausas el texto pasa a "Espera" y el número se mantiene.

El análisis no es más rápido: recorre todo el buzón a propósito. Lo que cambió es que ahora se ve que avanza.

También se corrigió el recuento por remitente: faltaban correos reenviados dentro de una misma conversación.
```

### 🇫🇷 Français (fr)
```
L'attente a désormais un seul chiffre : de 0 % à 100 %, du début à la fin de l'analyse. Il y avait trois compteurs successifs, et chaque changement ressemblait à un redémarrage. Pendant les pauses, le texte devient « Veuillez patienter » et le chiffre reste en place.

L'analyse n'est pas plus rapide : elle parcourt toute la boîte volontairement. Ce qui change, c'est qu'on la voit avancer.

Le comptage par expéditeur est corrigé : les e-mails renvoyés dans une même conversation manquaient.
```

### 🇮🇹 Italiano (it-IT)
```
L'attesa ora ha un solo numero: da 0% a 100%, dall'inizio alla fine dell'analisi. Prima erano tre contatori in fila e ogni cambio sembrava un riavvio. Nelle pause il testo diventa "Attendere" e il numero resta fermo.

L'analisi non è più veloce: percorre tutta la casella di proposito. Quello che cambia è che ora si vede avanzare.

Corretto anche il conteggio per mittente: mancavano le email rinviate all'interno della stessa conversazione.
```

### 🇷🇺 Русский (ru-RU)
```
У ожидания теперь один номер: от 0% до 100%, от начала анализа до конца. Раньше было три счётчика подряд, и каждая смена выглядела как перезапуск. Во время пауз появляется «Подождите», а число остаётся на месте.

Быстрее анализ не стал — он намеренно просматривает весь ящик. Изменилось то, что теперь видно его движение.

Исправлен и подсчёт по отправителю: терялись повторно присланные письма внутри одной переписки.
```

### 🇨🇳 中文 (zh-CN)
```
等待现在只有一个数字：从 0% 到 100%，覆盖整个分析过程。此前是三个接连出现的计数器，每次切换都像重新开始。暂停时文字会变成"请稍候"，数字保持不变。

分析并没有变快——它有意扫描整个邮箱。变化在于你能看到它在推进。

发件人统计也修好了：同一会话中重发的邮件此前会漏掉。
```

---

## 1.4 (versionCode 5)

O que o testador percebe: o ranking passa a encontrar remetente antigo, e a
análise **demora mais** por causa disso. A demora é a primeira coisa que alguém
reporta como bug, então ela é dita na segunda linha, não escondida no fim.

> Estas notas foram escritas para o 1.3, que nunca chegou a subir — o total real
> da caixa entrou logo depois e virou 1.4. O texto foi atualizado no lugar em vez
> de ganhar uma seção nova: nota de versão descreve o que o usuário recebe, e o
> usuário nunca recebeu o 1.3. Uma seção para uma versão que não existiu na loja
> só confundiria quem for consultar isto daqui a seis meses.

### 🇧🇷 Português (pt-BR)
```
Agora o ranking enxerga a caixa inteira, não só os e-mails recentes. Quem despejou centenas de mensagens e sumiu há dois anos era invisível — agora aparece.

Por isso a análise demora alguns segundos a mais. É de propósito: ela varre a caixa toda antes de montar a lista.

Também nesta versão:
• O Spam entra na contagem (a Lixeira, não)
• Uma nota nova explica por que o número aqui difere do da busca do Gmail
• A tela mostra quantos e-mails a sua conta tem
```

### 🇺🇸 English (en-US)
```
The ranking now sees your whole mailbox, not just recent emails. A sender that dumped hundreds of messages and went quiet two years ago used to be invisible — now it shows up.

So the analysis takes a few seconds longer. It is deliberate: it scans the whole mailbox before building the list.

Also:
• Spam is counted (Trash is not)
• A new note explains why the number here differs from Gmail search
• The screen now shows how many emails your account has
```

### 🇪🇸 Español (es)
```
Ahora el ranking ve todo el buzón, no solo los correos recientes. Quien soltó cientos de mensajes y desapareció hace dos años era invisible; ahora aparece.

Por eso el análisis tarda unos segundos más. Es a propósito: recorre todo el buzón antes de armar la lista.

También:
• El Spam entra en el recuento (la Papelera no)
• Una nota nueva explica por qué el número difiere de la búsqueda de Gmail
• La pantalla muestra cuántos correos tiene tu cuenta
```

### 🇫🇷 Français (fr)
```
Le classement voit désormais toute la boîte, pas seulement les e-mails récents. Un expéditeur qui a déversé des centaines de messages puis s'est tu il y a deux ans était invisible : il apparaît enfin.

L'analyse prend donc quelques secondes de plus. C'est voulu : elle parcourt toute la boîte avant de constituer la liste.

Également :
• Le spam est compté (pas la corbeille)
• Une note explique l'écart avec la recherche Gmail
• L'écran affiche combien d'e-mails contient votre compte
```

### 🇮🇹 Italiano (it-IT)
```
Ora la classifica vede l'intera casella, non solo le email recenti. Un mittente che ha riversato centinaia di messaggi e ha smesso di scrivere due anni fa era invisibile: adesso compare.

Per questo l'analisi impiega qualche secondo in più. È voluto: percorre tutta la casella prima di creare l'elenco.

Inoltre:
• Lo spam viene conteggiato (il cestino no)
• Una nota spiega la differenza con la ricerca di Gmail
• La schermata mostra quante email contiene il tuo account
```

### 🇷🇺 Русский (ru-RU)
```
Теперь рейтинг видит весь ящик, а не только свежие письма. Отправитель, который вывалил сотни писем и замолчал два года назад, раньше был невидим — теперь он появляется.

Поэтому анализ идёт на несколько секунд дольше. Так задумано: он просматривает весь ящик, прежде чем составить список.

Ещё:
• Спам учитывается (корзина — нет)
• Новая заметка объясняет расхождение с поиском Gmail
• На экране видно, сколько писем в аккаунте
```

### 🇨🇳 中文 (zh-CN)
```
排行榜现在会查看整个邮箱，而不只是最近的邮件。两年前倾倒了几百封邮件后就不再来信的发件人，以前完全看不到，现在会出现。

因此分析会多花几秒钟。这是有意为之：它会先扫描整个邮箱，再生成列表。

本次更新还包括：
• 垃圾邮件现在计入统计（回收站不计）
• 新增说明，解释这里的数字为何与 Gmail 搜索不同
• 界面会显示账户里共有多少封邮件
```
