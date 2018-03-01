**Outros idiomas:** [[English|Home]], [[Bahasa Indonesia|Home (Bahasa Indonesia)]], [[Deutsch|Home (German)]], [[Polski|Home (Polish)]], [[Русский|Home (Русский)]], [[中文|Home (中文)]]

Servidor de teste público disponível em **104.131.93.87**. Este servidor está sendo desenvolvido ativamente, então pode cair ou ser reiniciado às vezes.

Certifique-se de excluir seu perfil do WFC ou salvar o arquivo antes de se conectar ao servidor, ou então ele lhe dará um erro quando você se conectar. Para o DS, é necessário um Action Replay DS(i), flashcard ou emulador. Para o Wii/Wii U, seu console deve poder executar homebrews.

### Solução de problemas
Se você tiver problemas para se conectar ao servidor e obter um código de erro, dê uma olhada na página [[Troubleshooting|Troubleshooting (Brazilian Portuguese)]] para ver o que eles significam.

***

# Configuração do Nintendo DS/DSi/3DS/2DS
1. Certifique-se de que está usando o código correto do Action Replay DS(i) ([ver abaixo](#action-replay-dsi)) ou que você patcheou sua ROM com o WfcPatcher ([ver abaixo](#rom-patcher)).
2. Vá para o Nintendo Wi-Fi Connection Setup. Não use as Configurações do Sistema, e sim, crie um jogo com o modo online ativado.
3. Escolha "Options".
4. Escolha "Erase Nintendo WFC Configuration". (Ver a foto 1.) Isso permitirá que você faça um novo Friend Code no novo servidor para todos os jogos. Isso só precisa ser feito uma vez por console, não por jogo.
5. Configure uma nova conexão de ponto de acesso sem fio.
6. Configure "Auto-obtain DNS" para "No" e insira qualquer um dos endereços DNS da [[página da lista de servidores|List-of-Servers (Brazilian Portuguese)]] em "Primary DNS" e "Secondary DNS". Deixe "Auto-obtain IP" em "Yes". (Ver a foto 2.)
7. Salve suas configurações e saia do menu.

![Foto 1](http://i.imgur.com/DurhBxs.png) ![Foto 2](http://i.imgur.com/x7dfPVw.png)

#### Action Replay DS(i)
Os códigos do Action Replay DS(i) são o método mais 'legal' para ignorar a verificação do servidor. Eles permitirão que os cards de varejo se conectem ao novo servidor. Você precisará de um Action Replay DS(i) ou flashcard para usar eles. Por enquanto, você também precisará da ROM do jogo que deseja usar. Note que alguns jogos são incompatíveis e requerem um método de patches diferente para ser usado.

1. Baixe o WfcReplay v0.7 do Prof. 9 (requer o .NET 4.0): https://github.com/Prof9/wfcreplay/releases
2. Arraste e solte o arquivo ROM em `WfcReplay.exe`.
3. Use o código do arquivo de texto que foi criado na mesma pasta que a ROM.

#### Patcheador de ROMs
Se você não pode ou não quer usar os cheats do Action Replay, você pode patchear o seu jogo diretamente.

1. Baixe a versão mais recente do WfcPatcher: https://github.com/AdmiralCurtiss/WfcPatcher/releases
2. Arraste e solte o(s) arquivo(s) ROM em `WfcPatcher.exe`.
3. Use o arquivo ROM que agora possui (AltWfc) no final do seu nome de arquivo.

#### NitroHax (3DS)
Nota: isso é para usuários de 3DS que possuem firmware personalizado e têm a capacidade de instalar arquivos CIA.

1. Baixe a lista de cheats do NobodySSL: https://github.com/barronwaffles/NobodySSL/tree/master/nitro
2. Baixe a última versão do NitroHax (APENAS O NitroHax.cia): https://github.com/ahezard/NitroHax3DS/releases
3. Coloque ambos os arquivos na raiz do seu cartão SD.
4. Instale e exclua o 'NitroHax.cia`.
5. Inicie o NitroHax no menu principal.
6. Selecione o seu jogo na lista (se ele não for selecionado automaticamente) e use o botão <kbd>A</kbd> para ativar um cheat. Uma vez ativado, aperte <kbd>START</kbd> para iniciar o jogo. Uma vez aberto, não abra as configurações do WFC, pois removerá o cheat ativado.

***

# Configuração do Nintendo Wii/Wii U
**NOTA:** Você deve ter um Wii/Wii U com capacidade de executar homebrews, para usar o servidor personalizado; ou seja, o Homebrew Channel deve estar instalado (observe que isso anula a sua garantia). Você também deve excluir todas os saves anteriores que você tenha em um jogo. Formas de contornar isso podem ser possíveis no futuro, então faça um backup completo dos dados dos seus saves antes de excluí-los, se possível.

### Configuração geral
Independentemente do método escolhido para inicializar seus jogos, as seguintes etapas são necessárias para a conexão:
1. Vá para as configurações de internet do Wii/Wii U e escolha a conexão que você está usando.
2. Configure "Auto-obtain DNS" para "No".
3. Insira qualquer um dos endereços DNS da [[página da lista de servidores|List-of-Servers (Brazilian Portuguese)]] em "Primary DNS" e "Secondary DNS".
4. Salve as configurações e execute um teste de conexão. Deve ter êxito. No Wii U, você pode escolher "End" para ignorar o teste de conexão.

### Jogando via disco
Instale o [brainslug](http://save-nintendo-wifi.com/brainslug.zip) no seu cartão SD.
* Extraia-o para a pasta raiz do cartão SD (isso não parece funcionar a partir de uma unidade USB).
* Inicie o Brainslug através do Homebrew Channel e insira o jogo que deseja jogar quando solicitado.

### USB Loader
O **USB Loader GX** tem uma solução integrada para permitir conexões com servidores personalizados, localizada no menu de configurações da configuração do loader.
* Encontre a opção "Private Server" e altere o valor associado para "No-SSL".

Alternativamente, você pode usar o seguinte código Ocarina (agradeça ao FIX94 do GBAtemp por fazer este código): [Código Ocarina](http://save-nintendo-wifi.com/wii-nossl-ocarina.txt) | [Fonte](http://save-nintendo-wifi.com/wii-nossl-ocarina.7z)

***

Se você tiver dúvidas ou não conseguir fazer um jogo funcionar, você pode se juntar a nós em [#altwfc no Rizon](https://qchat.rizon.net/?channels=altwfc) (em inglês).