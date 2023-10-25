## **Termos comuns no mundo de desbloqueio do Switch**

Esta seção é dedicada a explicar uma série de termos comuns que são usados ao hackear o Nintendo Switch, bem como vincular uma série de recursos que podem ajudar desenvolvedores novatos ou usuários curiosos.

**Atmosphere:**

> Principal Custom Firmware da cena do Switch, nas quais todas as outras se baseiam. É desenvolvida primariamente por Michael “SciresM” e pelo grupo ReSwitched. É distribuida gratuitamente e seu código-fonte está publicamente disponível.
> 

**AutoRCM:**

> Um método que corrompe partes de seu boot0 e boot1, fazendo com que o Switch inicialize no RCM automaticamente. Usar isso requer um periférico adicional (como um computador, telefone, dongle ou bugiganga) para poder inicializar seu switch.
> 

**boot0 e boot1:**

> Como o próprio nome já sugere, são as duas partições do Switch que dão boot no console.
> 

**CFW:**

> Abreviação de "Custom Firmware". O firmware personalizado permite que você modifique completamente o funcionamento do seu switch.
> 

**OFW:**

> Abreviação de "Original Firmware". O firmware original do NS, sem modificações.
> 

**Deja Vu:**

> Uma cadeia de exploit inédita para o Nintendo Switch. A versão completamente sem patch desta cadeia concederá acesso ao TrustZone, o que efetivamente significa ser capaz de entrar no CFW. A parte TrustZone deste exploit foi corrigida na versão de firmware 5.0.0 e superior, mas o acesso homebrew normal ainda pode ser obtido até a versão de firmware 6.0.1.
> 

**Ban:**

> Revogação irreversível do acesso do console aos serviços online da Nintendo. Ao rodar jogos piratas no seu Switch, a menos que você tome medidas preventivas como o uso de uma EmuNAND ou de uma solução como o Incognito, seu console será marcado para um ban assim que for conectado à internet.
> 

**Brick:**

> Literalmente “tijolo” em inglês, é o termo utilizado para um dispositivo que por mau uso ou por uma falha qualquer deixe de funcionar, tendo a partir daí a mesma utilidade de um tijolo. Os processos de instalação de CFW são bastante seguros e amplamente testados, mas sempre existe o risco de algo dar errado (ou de você executar um software malicioso) e seu console brickar. Com isso em vista, é recomendável que você faça um backup da NAND e guarde-o a sete chaves - praticamente todos os bricks podem ser revertidos com esse backup.
> 

**Coldboot:**

> Refere-se à possibilidade de ligar um console desligado diretamente em CFW. Supostamente existem exploits que possibilitam isso e que estão sendo mantidos em segredo pelos desenvolvedores, na esperança que as vulnerabilidades envolvidas sejam herdadas pela revisão de hardware “Mariko”. Apesar de hoje o coldboot verdadeiro ser impossível no Switch, há algumas modificações de hardware que automatizam o processo de ligar o console em RCM e injetar a payload, essencialmente criando a possibilidade de coldboot.
> 

**eFuse:**

> Medida anti-downgrade implementada pela Nintendo no design do hardware do Switch. Trata-se de microscópicos fusíveis que são queimados em alguns updates de firmware. Na teoria, se o usuário tentar bootar uma firmware abaixo do número de fusíveis queimados, o console entra em pânico e não liga. Hoje existem recursos tanto para burlar a checagem de eFuses (vide Hekate) como para evitar que eles sejam queimados na instalação de um update.
> 

**Dongle:**

> Dispositivo que você pode conectar na porta USB C do seu switch para enviar automaticamente um payload se o seu switch estiver em RCM.
> 

**Encryption keys:**

> Chaves usadas para criptografar arquivos do Nintendo Switch. Estes podem ser dumpadas pelo Lockpick.
> 

**BISkeys:**

> Chaves específicas de cada console usadas para descriptografar a NAND.
> 

**EmuNAND ou EmuMMC:**

> Abreviação de Emulated NAND ou NAND Emulada, trata-se de conceito criado para a cena de hacking do 3DS que foi reaproveitado no Switch. A EmuNAND é uma cópia fiel da NAND que fica armazenada no cartão SD. Nada que acontece na EmuNAND (progresso de saves, instalações de jogos, erros, travamentos, etc.) afeta a verdadeira NAND. O espaço ocupado pela EmuNAND no cartão SD passa a funcionar efetivamente como se fosse a memória interna do console. Algumas das utilidades da EmuNAND são manter sua NAND sem vestígios de pirataria para evitar um ban, além de ser uma proteção extra contra bricks (se tua EmuNAND brickar, a NAND fica intacta e teu console continua a salvo).
> 

**ES Patches:**

> Abreviação para Eticket System Patches. São arquivos distribuídos separadamente que podem ser aplicados ao sistema pelo Atmosphère, burlando a verificação de legitimidade de jogos pelo Horizon e permitindo efetivamente a execução de jogos piratas no console. Também conhecidos como Signature Patches ou apenas SigPatches.
> 

**DNS:**

> Domain Name System. Basicamente, é a agenda de endereços da Internet. Se você visitar um site, o DNS é o que informa em qual servidor o site está hospedado.
> 

**fusee-gelee / ShofEL2:**

> Dois nomes para duas implementações diferentes do mesmo exploit. Este é um exploit que concede acesso bootrom completo ao Nintendo Switch do Tegra X1s RCM e nos permite rodar uma CFW. Este exploit requer um dispositivo externo e uma pequena modificação de hardware. fusee-gelee é desenvolvido por um ex-desenvolvedor ReSwitched, enquanto ShofEL2 é desenvolvido pela equipe failoverfl0w.
> 

**exFAT:**

> Sistema de alocação de arquivos mais utilizado em drives externos da atualidade. O Nintendo Switch não oferece suporte nativo a exFAT - é necessário inserir um cartão com essa formatação no console e conectá-lo à internet para que ele baixe os drivers necessários. O uso de cartões SD formatados em exFAT NÃO É RECOMENDADO para consoles rodando CFW e homebrew. A implementação feita pela Nintendo não prevê fechamento abrupto de processos e pode causar corrupção de todos os arquivos de seu cartão a qualquer momento.
> 

**FAT32:**

> Sistema de alocação de arquivos amplamente utilizado no passado, mas que encontra-se um tanto obsoleto por só permitir arquivos até 4GB de tamanho. Seu uso é preferível em Switches rodando CFW, pois a alternativa, exFAT, apesar de ser mais moderna permitir arquivos maiores, oferece um grande risco de corrupção quando rodando homebrews, devido à sua implementação acoxambrada no Horizon por parte da Nintendo. Apesar do limite de arquivos até 4GB, você pode instalar qualquer jogo em um cartão FAT32 - basta fazê-lo por rede ou por USB. A única restrição é a impossibilidade de colocar o .nsp ou o .xci maior que 4GB direto no cartão.
> 

**Jig:**

> Refere-se a uma peça de hardware que você pode colocar no trilho Joycon para entrar no RCM.
> 

**Hekate:**

> O mais popular bootloader da cena do Switch, e por ótimos motivos. Desenvolvido por CTCaer, o Hekate possui uma grande gama de funções, possibilitando a realização de backups e restores seguros da NAND, boot do Atmosphère ou de qualquer outra payload por chainload, limpeza de logs de erro suspeitos da NAND, aplicação de patches para a melhoria de performance de alguns homebrews e configuração de AutoRCM. Independente de qual CFW você for usar, o Hekate deveria ser sua payload padrão. Qualquer outra payload que você queira usar pode ser colocada na pasta /bootloader/payloads/.
> 

**Homebrew:**

> É o nome que se dá a aplicativos “caseiros” desenvolvidos para rodar no Nintendo Switch ou em qualquer outro console. Exemplos de homebrew incluem editores salvos, emuladores e ports de jogos do PC, mas também podem incluir jogos completamente originais. Para executar este código, você precisa ter um exploit.
> 

**hactool:**

> Software usado para descriptografar arquivos do Nintendo Switch, como arquivos .XCI e .NSP.
> 

**Horizon:**

> É o nome do sistema operacional oficial do Nintendo Switch.
> 

**KIP:**

> Abreviação de Kernel Initial Process. Esses arquivos podem ser carregados quando o switch inicializa na CFW e fornecem funcionalidade adicional.
> 

**NAND ou SysNAND:**

> O sistema de arquivos interno usado pelo Switch. Contém boot0 e boot1, bem como PRODINFO e várias outras partições. É nela que ficam os saves, os perfis de usuário, as configurações, os jogos instalados internamente e outras informações como telemetria, histórico de uso e logs de erro que são enviados para a Nintendo. A NAND do Switch tem 32gb.
> 

**Incognito:**

> Função do Tinfoil que deliberadamente apaga e cria um backup da prodinfo do console, oferecendo a opção de reinjetá-la posteriormente. Sem uma prodinfo válida, o console não consegue ser identificado pela Nintendo ao conectar-se à internet. Isso tem duas implicações: você não pode ter seu certificado banido, mas, em contrapartida, fica impossível conectar-se aos servidores da Nintendo. É como se fosse um auto-banimento, só que temporário e reversível. Utilizar algum método para remover ou ocultar a prodinfo do teu console é o indicado para utilizar o /hbg/shop e outros shops do Tinfoil.
> 

**Lan-Play :**

> Software de computador que, se utilizado em conjunto com um Switch adequadamente configurado (que não precisa necessariamente estar rodando CFW), possibilita o redirecionamento do tráfego de LAN do console para um servidor remoto, efetivamente criando a possibilidade de jogar jogos que possuam a funcionalidade de Lan online por fora dos servidores da Nintendo (Splatoon, Mario Kart 8, Pokkén Tournament e etc.).
> 

**LayeredFS:**

> Trata-se de uma funcionalidade presente no Atmosphère que possibilita a aplicação de diversos tipos de mods a jogos, utilizando-se de uma estrutura de pastas específica contendo o TitleID do jogo em questão. O LayeredFS é a lógica que está por trás da aplicação de temas ao menu do Switch (modificando-se, no caso, os arquivos dos menus do Horizon), bem como da substituição do álbum ou qualquer outro título pelo Homebrew Menu. Essa funcionalidade também é frequentemente utilizada para a aplicação de traduções a jogos.
> 

**nx-hbloader:**

> Programa intermediário usado para carregar o Homebrew Launcher da CFW desenvolvido pela Switchbrew. Vem junto com o Atmosphere.
> 

**NSZ:**

> Os arquivos NSZ são funcionalmente idênticos aos arquivos NSP. Seu único objetivo é alertar o usuário de que ele contém arquivos NCZ compactados. Os arquivos NCZ podem ser misturados com arquivos NCA no mesmo contêiner. Estes arquivos NCA compactados são descriptografados e compactados usando zStandard, isso auxilia durante o download e instalação dos arquivos.
> 

**PRODINFO:**

> Uma partição no NAND do seu switch. Isso junto com boot0 e boot1 é a única parte de seu switch que pode torná-lo não inicializável se modificado incorretamente. O Atmosphere faz o backup dessa partição na inicialização e é incluído em seu backup NAND.
> 

**Mariko:**

> Investigando o conteúdo da atualização 5.0 do Nintendo Switch, alguns dataminers encontraram uma referência a um modelo do console chamado pelo codinome “MARIKO”. Sabemos hoje que o codinome Mariko referia-se ao Nintendo Switch Lite e o Switch V2.
> 

**.NRO:**

> Principal formato de arquivo utilizado pelos homebrews. Tipicamente devem ser colocados dentro da pasta /switch/ do cartão SD para que apareçam no Homebrew Menu.
> 

**RCM:**

> Uma abreviação para "Recovery Mode". Quando se fala em hackear o switch, isso normalmente se refere ao modo de recuperação no chip Tegra X1 que está incluído no NS. Pode ser inserido mantendo pressionado o botão home do Tegra X1. Este botão não é igual ao botão home dos joycons.
> 

**NX:**

> É o codinome dado ao Nintendo Switch pela Nintendo antes do console ser revelado ao grande público. Na cena de hacking, é frequente referir-se ao console por essa sigla até hoje.
> 

**Payload:**

> Arquivo enviado pela porta USB-C do console enquanto ele se encontra em modo RCM, visando abusar da vulnerabilidade fusée-gelée e possibilitar o boot de uma CFW ou bootloader no console. As payloads mais comumente utilizadas são o Hekate, o fusee (que é a payload do Atmosphère puro).
> 

**Rekado:**

> Aplicativo de injeção de payloads para Android. Contanto que você possua em mãos um cabo OTG (USB-C para a porta USB do seu celular), é possível utilizá-lo para substituir o TegraRcmGUI ou o dongle no processo de boot.
> 

**TegraRCMGUI / fusee-interface-tk:**

> Software usado para injetar um payload pelo computador.
> 

**Signature Patches / SigPatches:**

> Arquivos distribuídos separadamente que podem ser aplicados ao sistema pelo Atmosphère, burlando a verificação de legitimidade de jogos pelo Horizon e permitindo efetivamente a execução de jogos piratas no console. Também conhecidos como ES Patches.
> 

**Tegra X1:**

> Um chip feito pela Nvidia que é usado no Nintendo Switch.
> 

**XCI/NSP:**

> Formato usado para instalar jogos no NS. XCI é dump de um cartucho, enquanto NSP é um dump de títulos digitais.
> 

**Warmboot:**

> É o termo que se refere à possibilidade de ligar o console com CFW uma vez que ele já tenha sido ligado em CFW anteriormente. A função de religar o console para a última payload utilizada, adicionada ao Atmosphère na versão 0.8.4, é essencialmente uma forma de warmboot.
> 

**Tinfoil:**

> Originalmente desenvolvido por Adubbz, o Tinfoil é um homebrew cujo desenvolvimento foi abandonado. Foi o primeiro instalador de arquivos no formato .nsp disponível, e eventualmente incorporou funcionalidades de instalação por rede e USB. Sua interface sempre foi bastante rudimentar. Quando Adubbz abandonou o projeto, um outro desenvolvedor, Blawar, patenteou o nome Tinfoil e renomeou seu antigo homebrew Dz para Tinfoil. XorTroll assumiu o desenvolvimento do antigo Tinfoil, mas devido à situação legal envolvendo o nome patenteado por Blawar, teve que renomear o projeto para Goldleaf. O novo Tinfoil, antigo Dz, é também distribuído em uma versão customizada pela Team Xecuter com o nome de SX Installer, e o homebrew Lithium, também de autoria de Blawar, nada mais é que uma versão mais leve e enxuta dele. O repositório do antigo Tinfoil ainda está disponível no GitHub, e o novo Tinfoil foi removido da plataforma por violar as regras de direitos autorais, podendo ser baixado de seu site.
>