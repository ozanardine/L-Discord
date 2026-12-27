# L Gamer

Aplicativo independente para Windows 10 e 11 x64. Usa o WireSock para direcionar o Discord pela VPN, com os demais aplicativos na conexão normal. O painel também permite acompanhar o desempenho dos jogos, ajustar o plano de energia, limpar temporários e localizar caches do Escape from Tarkov. As ferramentas funcionam sem VPN.

**[Baixar a versão mais recente para Windows x64](https://github.com/ozanardine/L-Discord/releases/latest)**

Em **Assets**, escolha `L-Gamer-…-Windows-x64.zip` para uma instalação nova. O ZIP com o nome `L-Discord` e o arquivo `latest.txt` atendem ao atualizador. Os pacotes que o GitHub chama de *Source code* contêm a documentação deste repositório.

## Primeira instalação

1. Clique com o botão direito no ZIP, escolha **Extrair tudo** e mantenha os arquivos juntos em uma pasta local com permissão de escrita.
2. Abra **L Gamer.exe**. O executável não tem certificado Authenticode. Confira a origem do arquivo antes de usá-lo. O app requer .NET Framework 4.8 e o painel integrado usa [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
3. Se você quer apenas o [contador de desempenho](#contador-de-desempenho), já pode usá-lo. Para usar a VPN, instale o Discord para Windows na pasta padrão do seu usuário. Se aparecer **Instalar WireSock**, siga o assistente oficial. A instalação do driver e dos serviços exige permissão de administrador e pode interromper a internet brevemente. Para uso pessoal, há a [edição gratuita](https://wiresock.net/license/wiresock_eula). Deixe o L Gamer controlar a VPN. A janela do WireSock pode ficar fechada.
4. Com a VPN desligada, clique em **+** em **Rotas** ou em **Configurar rotas**. Entre na sua conta [Proton VPN](https://protonvpn.com/free-vpn) na janela integrada e faça a verificação que a Proton solicitar. A partir da **2.7.0**, esse fluxo solicita até nove perfis WireGuard gratuitos e os salva no cofre desta conta do Windows. O L Gamer usa a página oficial de [configuração do WireGuard](https://protonvpn.com/support/wireguard-configurations).
5. Acompanhe o progresso e mantenha a janela aberta. O L Gamer pula os servidores já salvos e fecha a janela ao completar as nove rotas. Se alguma estiver indisponível ou a Proton solicitar outra verificação, os perfis salvos continuam disponíveis. Um perfil basta para conectar. Use **Modo manual** antes de entrar para escolher uma rota por vez.
6. Escolha um perfil e clique em **Conectar**, ou dê dois cliques no perfil. Aguarde **VPN conectada**. Se o Discord já estava aberto, reiniciá-lo renova as conexões e interrompe chamadas e transmissões.

O conjunto inclui México (#6 e #10), Estados Unidos (#28, #148, #38 e #86), Canadá (#4 e #24) e Países Baixos (#30). A disponibilidade depende da conta e da Proton. O L Gamer não revoga certificados. Se você tiver um certificado do L Gamer na Proton sem uma cópia local, importe seu arquivo `.conf` ou gere outra configuração manualmente com nome diferente. A criação automática depende da estrutura da página e pode ser interrompida por alterações no site ou pelos [limites de uso da Proton](https://proton.me/legal/terms).

## Atalhos e preferências

Passe o mouse sobre os ícones para ver as dicas. Na primeira abertura do painel e após a importação, o app mede o ping dos servidores salvos. A estrela marca a menor mediana de três respostas. **N/D** indica respostas insuficientes. A latência no Discord pode ser diferente.

Na **engrenagem**, você pode ativar a seleção do menor ping, a minimização ao conectar e duas ações independentes para o Discord. Uma abre o Discord se estiver fechado. A outra, **Reiniciar o Discord ao conectar**, renova a rota se ele já estiver aberto. As duas vêm desligadas em instalações novas.

**Atenção** ao usar o botão de reiniciar ou ativar o reinício ao conectar. O Discord fecha e reabre sem confirmação, o que encerra chamadas e transmissões. Se ficar na bandeja por três segundos, o L Gamer força a saída. Salve o trabalho antes.

- **Iniciar com o Windows na bandeja** abre o app minimizado quando você entra no Windows.
- **Conectar à rota de menor ping ao entrar no Windows** também ativa o início na bandeja. O app mede os perfis salvos e conecta apenas o Discord à rota com a menor mediana válida. Se a rede demorar, ele repete a medição por até 45 segundos. Sem resposta válida, não inicia uma conexão. Use o menu da bandeja para cancelar.
- Abrir o app manualmente ou atualizar não inicia uma conexão. Desligar o início com o Windows também desliga a conexão automática.
- **Minimizar para a bandeja ao clicar no X** mantém o aplicativo aberto e a VPN ativa ao fechar a janela. A opção vem desligada. Para encerrar, clique com o botão direito no ícone da bandeja e escolha **Sair**. Se houver uma sessão da VPN, confirme a desconexão.

A bolinha mostra o estado da VPN na **bandeja** e na **barra de tarefas**, mesmo com o painel minimizado. **Vermelho** indica que a VPN está desligada ou sem confirmação, **amarelo** indica uma tentativa de conexão e **verde** indica que o WireSock confirmou a sessão. Passe o mouse sobre o ícone da bandeja para ler o estado. Se você fixou a mesma cópia do L Gamer, o Windows usa o botão fixado. Para usar só a bandeja ao minimizar, desative **Manter o indicador da VPN na barra de tarefas ao minimizar** na engrenagem.

Ao minimizar, clique no ícone ao lado do relógio ou no atalho fixado na barra de tarefas para restaurar a janela no tamanho anterior. Para mudar de país, desconecte primeiro. Se for mover ou apagar a pasta do app, desative o início automático antes.

## Contador de desempenho

Com o L Gamer aberto, deixe o jogo em primeiro plano. Use **janela sem bordas** ou **janela**. Em tela cheia exclusiva, a sobreposição pode ficar oculta. O contador funciona sem VPN, MSI Afterburner ou RTSS.

| Controle | Ação |
| --- | --- |
| **Ctrl + Shift + F10** ou botão **FPS** | Mostrar o contador ou ocultá-lo e parar a coleta |
| **Ctrl + Shift + F11** | Percorrer as nove posições da tela e salvar a posição |
| **Controles ao lado de FPS** ou botão direito em **FPS** | Personalizar o contador |
| Botão direito na bandeja | Ligar, desligar, mudar de posição ou personalizar |

A partir da **2.7.1**, use **Ctrl + Shift + F10** dentro do jogo para escolher a janela em foco. Pelo botão **FPS** ou pelo menu da bandeja, volte ao jogo em até 30 segundos. A primeira janela compatível que ficar em foco por meio segundo será selecionada. O botão mostra **…** durante a espera. Clique de novo para cancelar.

Ao minimizar o jogo ou usar **Alt + Tab**, o painel desaparece e a coleta pausa. Ao voltar à mesma janela, as métricas recomeçam com um novo histórico. Fechar a janela encerra o contador. Para trocar de jogo, desligue o contador e ligue de novo no outro jogo.

### Escolha quanto espaço usar

- **Mínimo** é o novo padrão. Mostra FPS e ms numa linha discreta. Para ver só FPS, desmarque **ms**.
- **Faixa** combina os indicadores do jogo, da CPU e da GPU em uma linha horizontal.
- **Compacto** organiza os indicadores por linha e inclui o 1% low e o uso de RAM.
- **Clássico** preserva o painel original completo com o gráfico e as métricas fixas.

Clique nas métricas para mostrar ou ocultar cada uma. A prévia usa dados de exemplo. Cada um dos três modelos menores lembra sua seleção. **Restaurar** recupera as métricas originais daquele modelo. Escolha uma das nove regiões, ajuste tamanho (75% a 150%), opacidade do fundo e margem da borda. No centro, a margem não se aplica. **Salvar** aplica os ajustes inclusive durante uma partida. **Cancelar** ou **Esc** descarta a edição.

### Como ler as métricas

- **FPS** e **ms** mostram a taxa de apresentação e o tempo médio por quadro no último segundo. O gráfico do modelo clássico mostra os últimos 90 intervalos. O ping da VPN é medido separadamente.
- **1% low** converte em FPS a média dos tempos do 1% de quadros mais lentos dos últimos 10 segundos. Aparece a partir de 100 amostras.
- **Hz** mostra a taxa configurada no Windows para a tela do jogo. Uso de CPU, GPU e RAM são do PC inteiro. Os MHz da CPU são uma estimativa. Os sensores da GPU dependem do driver AMD ou NVIDIA e podem corresponder a outra placa em PCs com várias GPUs.
- **CPU °C** consulta somente o Windows. Quando o firmware identifica uma única [zona térmica](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/global-thermal-mgmt) da CPU e fornece uma leitura válida, o contador mostra a temperatura dessa zona. Ela pode diferir da temperatura interna do processador. Um traço indica leitura indisponível. Essa métrica vem oculta nos modelos menores. A versão 2.5.1 deixou de consultar arquivos da AMD e sensores compartilhados do HWiNFO. Se você iniciou um registro na AMD, interrompa-o no próprio AMD Software.

O contador mantém uma janela externa, sem injetar código no jogo nem instalar drivers. As medições ficam no PC. O [PresentMon 2.6.1 da Intel](https://github.com/GameTechDev/PresentMon/blob/v2.6.1/README-ConsoleApplication.md) usa os eventos de desempenho do Windows com filtro pelo processo do jogo e rastreamento de teclado e mouse desativado. O L Gamer chama esse coletor somente para FPS, ms ou 1% low. Selecione apenas essas métricas para manter o auxiliar de sensores desligado. O auxiliar consulta os sensores escolhidos no modelo.

Se o Windows não permitir identificar o processo ao usar o atalho, as métricas de quadros ficam indisponíveis. Os sensores selecionados continuam funcionando quando disponíveis. O contador não altera permissões. Se o L Gamer for encerrado à força ou o Windows não confirmar a parada, o PresentMon pode continuar até o fim do ciclo de 10 minutos.

Confira as regras do jogo. O [BattlEye](https://www.battleye.com/support/faq/) informa que o desenvolvedor pode restringir sobreposições. O L Gamer não tem homologação do BattlEye. Se o jogo bloquear a sobreposição ou exibir um aviso de incompatibilidade, desligue o contador.

## Ferramentas

Clique na **chave inglesa** para analisar o PC. A seta circular repete a análise. Cada alteração pede confirmação.

- **Plano de energia** oferece Desempenho Máximo em desktops compatíveis ou Alto desempenho quando disponível. O programa pode adicionar o plano se necessário. A troca vale para o PC inteiro e pode aumentar o consumo e a temperatura. Não há garantia de ganho de FPS. **Restaurar** reativa o plano anterior e deixa o plano adicionado disponível. Em computadores com [Modern Standby](https://learn.microsoft.com/en-us/windows/win32/power/power-policy-settings), use os controles de energia do Windows.
- **Temporários do Windows** considera arquivos `.tmp` e `.temp` criados e modificados há pelo menos sete dias nas pastas Temp do usuário e do Windows.
- **Cache do Tarkov** localiza caches conhecidos do Escape from Tarkov e do BSG Launcher, inclusive na edição Steam. Feche o jogo, o Arena e o launcher antes de atualizar a análise e clicar em **Limpar**. Pastas do Arena, configurações, credenciais e capturas ficam de fora. O jogo pode recriar o cache na próxima abertura.

Confira a quantidade e o tamanho antes de confirmar. A exclusão é permanente. A limpeza ignora arquivos alterados ou em uso e não solicita elevação de permissões.

## Atualizações

Na **2.5.1 e nas versões anteriores com atualizador**, desconecte a VPN, clique na seta no topo e confirme **Baixar e instalar** uma última vez.

A partir da **2.6.0**, o L Gamer verifica o GitHub ao abrir e a cada seis horas. A seta também permite verificar na hora. O estado aparece ao lado da versão. Se a VPN, o contador de FPS ou uma operação estiverem em uso, o app aguarda. Quando estiver livre, ele baixa a atualização, confere a assinatura do aviso e o SHA-256 do ZIP, guarda uma cópia da versão anterior e reinicia sozinho, sem pedir confirmação. Se estava na bandeja, volta para lá. A atualização não reinicia o Discord.

Se você usa o **L Discord 2.1 ou 2.3**, atualize pelo próprio aplicativo. Seus perfis, preferências e atalhos continuam válidos na mesma conta do Windows. O nome exibido muda para L Gamer. Para preservar os atalhos, o arquivo antigo pode continuar com o nome `L Discord.exe`. Quem ainda usa o RotaSolo precisa desconectá-lo e fechá-lo antes de extrair o ZIP novo.

## Privacidade e limites

- Nunca envie sua senha, arquivos `.conf` ou a pasta de dados. Cada pessoa deve gerar seus próprios perfis. O cofre usa a proteção da conta do Windows. O WireSock Free mantém uma cópia temporária sem criptografia durante a sessão.
- O app compara o IPv4 externo do próprio L Gamer pelo [ipify](https://www.ipify.org/). O DNS continua no Windows. O IPv6 pode ficar fora de perfis que só cobrem IPv4. Se a VPN cair, o Discord pode voltar à conexão normal.
- Alterar o IP não muda a região de voz nem garante acesso ao Go Live. O projeto é independente e não tem vínculo oficial com o Discord, a Proton, o WireSock ou a Battlestate Games.

O arquivo **COMECAR-AQUI.txt** incluído no ZIP traz as instruções para consulta offline.
