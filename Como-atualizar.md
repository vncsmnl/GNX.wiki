# Como atualizar?

Aqui estará explicado como atualizar tanto a **FIRMWARE (**versão) do console quanto o **DESBLOQUEIO**.

---

## Atualizando o Desbloqueio (GNX)

Atualizar o GNX é muito mais simples que atualizar a Firmware. Você só precisa baixar a versão mais recente do GNX.

- A versão mais recente pode ser baixada no MediaFire do GNX, [aqui](https://www.mediafire.com/folder/f3rjw71he1uu7/GNX).
- Caso esse link não funcione, você pode acessar o link no Discord do GNX na aba “gnx-download”

Após ter baixado a versão do GNX mais recente, ao descompactar você terá duas pastas autoexplicativas.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled.png)

O seu objetivo aí é passar o conteúdo dentro da pasta “Copie o conteúdo desta pasta para o cartão SD”. Muito simples né? Mas tem um porém.

Conforme as coisas vão sendo atualizadas, principalmente o próprio Atmosphere, **alguns arquivos obsoletos vão ficando no seu SD**, podendo causar alguns conflitos.

Caso você passe a ter algumas mensagens de erro ou algum problema com o desbloqueio, recomenda-se **************************************************apagar a pasta ATMOSPHERE************************************************** do seu SD e passar a do pacote novamente, isso faz com que qualquer arquivo obsoleto que possa estar conflitando seja removido. 

Tome muito cuidado para não apagar as pastas **NINTENDO, EMUTENDO E EMUMMC**.

Mas o que são essas pastas que **VOCÊ NÃO DEVE APAGAR?**

- Nintendo - Onde ficam seus saves, jogos e coisas afins relacionados a sua SysNand
- Emutendo e Emummc - É a mesma coisa que a pasta Nintendo mas relacionada a sua Emunand
- **NÃO SE PREOCUPE, VOCÊ NÃO PERDERÁ SEUS SAVES CASO FAÇA O QUE FOI SUGERIDO ACIMA!**
- Caso tenha mais curiosidade sobre as pastas no SD, visite [Significado das Pastas](https://www.notion.so/Significado-das-Pastas-4c5896e09bf34845a14eb10c04ea70f5?pvs=21)

---

[Assistência da Nintendo
: Informações de Atualização do Nintendo Switch](https://pt-americas-support.nintendo.com/app/answers/detail/a_id/26430/~/informa%C3%A7%C3%B5es-de-atualiza%C3%A7%C3%A3o-do-nintendo-switch)

Estar seguro ou não para atualizar é ditado pelo Atmosphere. Geralmente as atualizações que mudam o número inicial, tipo de 12.0.0 para 13.0.0, são as mais críticas e que demoram mais para sair a versão do Atmosphere compatível (cerca de 6/7 dias). De toda forma, **tome cuidado para não atualizar seu switch para uma versão que não tenha suporte do desbloqueio ainda.**

Note que a cada atualização existe o risco de algumas homebrews passarem a não funcionar direito, ou não funcionarem at all. Então pese os pros e contras antes de atualizar.

Dito isso. Vamos ao guia de como atualizar sua firmware. Usaremos a homebrew Daybreak para isso. Se você já usa o pacote do GNX, essa homebrew já estará no pacote, caso não, basta adiciona-la ao seu switch:

- Baixe em: [Daybreak](https://github.com/Atmosphere-NX/Atmosphere/releases). O daybreak é distribuído pelo mesmo criador do Atmosphere, SciresM. Então ao baixar a versão mais recente do Atmosphere, o daybreak vai estar lá. Caso queira instalar **só** o daybreak, passe apenas o arquivo .nro para a pasta switch no seu SD.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%201.png)

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%202.png)

Além do Daybreak, baixe a versão da firmware para a qual seu switch será atualizado. Vou deixar abaixo os locais onde eu geralmente baixo a versão fw que quero atualizar:

- Você pode usar a Homebrew no pacote “All-in-One Switch Updater”. Ela baixa a firmware direto do site do Darthstein. O que facilita, já que você faz o download diretamente do switch;
- [Darthstein](https://darthsternie.net/switch-firmwares/) → Para mim é o melhor site, só que as vezes ele demora um pouco a dumpar a firmware.
- [Archive.org](https://archive.org/download/nintendo-switch-global-firmwares/) → Tem todas as firmwares aqui também, mas não é TÃO amigável quanto ao darthstein.

Tendo tudo isso pronto, vamos ao tutorial:

Lembrando que esse método de atualização usando o Daybreak pode ser usado tanto pela Emunand quanto SysNand, mas pela SysNand (com acesso aos servidores Nintendo) você pode simplesmente atualizar como atualizaria um console normalmente.

1) Comece baixando a versão da firmware e coloque a pasta DESCOMPACTADA na raiz do seu SD. Dica: Evite ficar tirando o cartão do seu Switch. O slot é muuuito sensível e pode quebrar. Para evitar esse problema, acesse o SD do seu Switch pelo Hekate ou por ftpd. Pelo Hekate você ainda precisará do PC, mas não precisará ficar retirando o SD do switch.

Para acessar o SD pelo Hekate comece acessando o HB menu (normalmente abrindo o álbum):

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%203.png)

Em seguida procure por Hekate Toolbox/GNX Toolbox. 

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%204.png)

Entre na opção “Reboot to Hekate” e certifique-se que em Hekate Profile a opção “Hekate Menu” esteja selecionada. Depois vá em Reboot Now!

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%205.png)

Você será enviado para o Hekate propriamente dito. Entre na aba Tools.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%206.png)

Depois entre na opção “USB Tools”.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%207.png)

E por fim entre na opção “SD Card”. Aqui você já pode conectar seu Switch no seu PC e o conteúdo do seu SD irá aparecer como mágica.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%208.png)

É isso. Tendo acesso ao seu SD, seja da forma tradicional, conectando-o diretamente ao seu PC, ou pelo Hekate. Coloque a pasta da firmware DESCOMPACTADA, na raiz do seu SD. Após isso pode voltar seu SD para o switch/sair do hekate e voltar para a EmuNand.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%209.png)

2)  Acesse o Daybreak segurando R e entrando em um jogo enquanto segura o R e siga os prints. Comece indo em Install.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%2010.png)

Procure a pasta com a Firmware que você descompactou no passo 1.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%2011.png)

O daybreak irá verificar se é um update válido, isso demora alguns segundos. Após isso clique em Continue.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%2012.png)

Nessa parte selecione se você quer resetar para as configurações de fábrica ou preservar as configurações. Por via de regra, selecione “Preserve Settings”

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%2013.png)

Nessa opção de selecionar a variante do driver, dê preferência em instalar o FAT32 + exFAT.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%2014.png)

Após isso, confirme que quer atualizar e aí o processo irá começar.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%2015.png)

Após a finalização do processo, selecione “Reboot” e pronto. Seu console estará atualizado.

![Untitled](Como%20atualizar%203fe7e90d01c3477eb6c5cec5d2013fe5/Untitled%2016.png)

Você pode confirmar que seu console foi atualizado indo em Configurações e depois em Sistema, lá no final.

---