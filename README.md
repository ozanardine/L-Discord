# L Gamer

Aplicativo independente para Windows 10 e 11 x64. Usa o WireSock para direcionar o Discord pela VPN, com os demais aplicativos na conexão normal. O painel também permite ajustar o plano de energia, limpar temporários e localizar caches do Escape from Tarkov. As ferramentas funcionam sem VPN.

**[Baixar a versão mais recente para Windows x64](https://github.com/ozanardine/L-Discord/releases/latest)**

Em **Assets**, escolha `L-Gamer-…-Windows-x64.zip` para uma instalação nova. O ZIP com o nome `L-Discord` e o arquivo `latest.txt` atendem ao atualizador. Os pacotes que o GitHub chama de *Source code* contêm a documentação deste repositório.

## Primeira instalação

1. Clique com o botão direito no ZIP, escolha **Extrair tudo** e mantenha os arquivos juntos em uma pasta local com permissão de escrita.
2. Abra **L Gamer.exe**. O executável não tem certificado Authenticode. Confira a origem do arquivo antes de usá-lo. O app requer .NET Framework 4.8 e o painel integrado usa [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
3. Para usar a VPN, instale o Discord para Windows na pasta padrão do seu usuário. Se aparecer **Instalar WireSock**, siga o assistente oficial. A instalação do driver e dos serviços exige permissão de administrador e pode interromper a internet brevemente. Para uso pessoal, há a [edição gratuita](https://wiresock.net/license/wiresock_eula). Deixe o L Gamer controlar a VPN. A janela do WireSock pode ficar fechada.
4. Com a VPN desligada, adicione pelo menos uma rota em **Rotas**. É possível usar os dois provedores no mesmo PC.
5. Escolha o perfil e clique em **Conectar** ou dê dois cliques sobre ele. Aguarde **VPN conectada**. Se o Discord já estava aberto, reiniciá-lo renova as conexões e interrompe chamadas e transmissões.

### Buenos Aires 1 pela Jantit

Com a VPN desligada, clique em **Rotas → Jantit**. O L Gamer abre o [cadastro gratuito de Buenos Aires 1](https://www.vpnjantit.com/create-free-account?server=ar1&type=WireGuard). O aplicativo permite carregar os serviços de anúncios e consentimento da página na sessão privada do aplicativo. Essa alteração fica restrita ao painel da Jantit.

1. Se aparecer **Your privacy choices**, escolha a opção de cookies que preferir. O L Gamer aguarda a sua decisão.
2. **Resolva o CAPTCHA e mantenha a janela aberta.** O L Gamer tenta enviar o cadastro com o nome sugerido e importar o perfil. Se a página ficar parada ou você mudar o nome, use **Criar e importar** no rodapé do aplicativo.
3. Na versão **2.10.4**, o botão laranja muda para **Baixar e importar** após o envio. Se o download não começar, use esse botão na mesma janela. Ele procura o arquivo sem repetir o cadastro. Se a página não confirmar a conta ou não disponibilizar o arquivo, confira o aviso acima do botão.

Se a Jantit exibir um aviso de bloqueador antes do cadastro, use o botão de recarregar da página. Se o aviso persistir, use **Abrir no navegador** e **Importar .conf**. Não é preciso alterar as configurações globais do computador.

O programa verifica o servidor antes de salvar o perfil WireGuard no cofre do Windows. O arquivo `.conf` e o QR code permitem configurar o acesso e devem ficar em sigilo. Clique em **Conectar** quando quiser usar a rota.

Quando a sessão confirmar o cadastro, a versão 2.10.4 tenta ler **Expiration Date** ou o horário do aviso **active until**, mesmo se o campo não estiver disponível. Quando os horários diferem em até dois segundos, usa o mais cedo. Sem fuso explícito, o L Gamer só considera UTC+7 se a conversão for compatível com a hora de emissão e o prazo da conta. Se a página informar apenas o número de dias, o prazo é estimado desde o envio. A Jantit define o vencimento real.

Se aparecer **Confirmar validade**, cole a data da Jantit com **Horário da Jantit (UTC+7)** selecionado. Confira a prévia do horário local antes de salvar. Se já converteu para sua hora local, escolha **Horário do PC**. O aplicativo não recalcula automaticamente as datas dos perfis antigos.

**Para renovar**, ative **Preparar renovação da Jantit ao vencer** na engrenagem. A opção vem desligada. Com o app em segundo plano, o L Gamer avisa pela bandeja. O cadastro abre uma vez quando o painel estiver em primeiro plano, livre e com a VPN desligada. Se a VPN estiver ativa, desconecte quando puder. Cada emissão requer um novo CAPTCHA. A substituição preserva os perfis da Proton. A página de resultado da sessão privada pode ser perdida ao fechar a janela.

**Modo manual** interrompe o preenchimento automático. Se o site mudar ou o download falhar, confira se o acesso já foi criado antes de repetir o cadastro. Baixe o arquivo individual pelo site ou use **Abrir no navegador** e volte a **Jantit → Importar .conf**. O botão aceita apenas `ar1.vpnjantit.com:1024` ou um IP confirmado pelo DNS desse servidor na mesma porta.

A [Jantit](https://www.vpnjantit.com/free-wireguard-argentina) controla a disponibilidade, o prazo efetivo e os [limites de criação de contas gratuitas](https://www.vpnjantit.com/terms-and-service). Os perfis são pessoais.

### Rotas alternativas pela Proton

Clique em **+** em **Rotas** ou em **Configurar rotas**. Entre na sua conta [Proton VPN](https://protonvpn.com/free-vpn) na janela integrada e faça a verificação que a Proton solicitar. Esse fluxo solicita até nove perfis gratuitos e os salva no cofre desta conta do Windows. O L Gamer usa a página oficial de [configuração do WireGuard](https://protonvpn.com/support/wireguard-configurations).

Mantenha a janela aberta. O L Gamer pula os servidores já salvos e fecha a janela ao completar as nove rotas. Se alguma estiver indisponível ou a Proton solicitar outra verificação, os perfis salvos continuam disponíveis. Use **Modo manual** antes de entrar para escolher uma rota por vez.

O conjunto inclui México (#6 e #10), Estados Unidos (#28, #148, #38 e #86), Canadá (#4 e #24) e Países Baixos (#30). A disponibilidade depende da conta e da Proton. O L Gamer não revoga certificados. Se você tiver um certificado do L Gamer na Proton sem uma cópia local, importe seu arquivo `.conf` ou gere outra configuração manualmente com nome diferente. A criação automática depende da estrutura da página e pode ser interrompida por alterações no site ou pelos [limites de uso da Proton](https://proton.me/legal/terms).

## Modo otimizado para o Discord

Em **Preferências**, ative **Modo otimizado · chat e imagens diretos (experimental)**. O efeito começa na próxima conexão. Para que o Discord abra novas conexões, reinicie-o fora de uma chamada. A opção vem desligada e funciona tanto com a Proton quanto com a Jantit.

O L Gamer consulta o DNS do Windows a cada conexão e exclui do túnel os IPs públicos conhecidos da API, do Gateway e dos servidores de imagens do Discord. Esses destinos recebem seu IP normal. A regra vale para os executáveis do Discord. O app não lê mensagens, não instala certificados e não muda o DNS do Windows.

O [WireSock filtra por IP e aplicativo](https://wiresock.net/documentation/wiresock-secure-connect/advanced-parameters). O [Discord usa infraestrutura comum para voz e vídeo](https://discord.com/blog/how-we-moved-discord-voice-to-the-edge). O restante do tráfego compatível, inclusive voz, câmera e compartilhamento de tela, pode passar pela VPN. Não há garantia de separar apenas a tela. Destinos com o mesmo IP compartilham a regra. IPs novos podem usar a VPN até a próxima conexão.

Se o DNS falhar para um serviço essencial ou o WireSock não confirmar as exclusões, o L Gamer cancela a conexão. Se o Go Live deixar de funcionar, desative o modo otimizado e reconecte para voltar ao modo padrão.

## Como escolher a rota

Por padrão, o painel mede a estabilidade ao abrir e após a importação. Passe o mouse sobre a rota para ver ping mediano, oscilação e quantidade de respostas. O L Gamer testa o caminho até o servidor VPN. A latência e a qualidade da transmissão dentro do Discord também dependem do restante do trajeto.

- A estrela indica a menor pontuação entre as rotas elegíveis. Em oito tentativas, o app soma o ping mediano, o dobro da oscilação média entre respostas, metade do pico acima da mediana e cinco pontos por ponto percentual sem resposta. Buenos Aires 1 tem uma preferência de cinco pontos se receber as oito respostas e a oscilação for de até 10 ms.
- O app exige pelo menos seis respostas para selecionar uma rota automaticamente. **Instável** indica uma a cinco respostas e **N/D** indica nenhuma. Alguns servidores bloqueiam esses testes. Você ainda pode tentar a conexão manual. Perfis marcados como **Vencida** precisam de renovação.
- Na engrenagem, **Selecionar a rota mais estável no painel** seleciona o melhor resultado sem conectar. O L Gamer mantém a sua escolha se você selecionar outra rota durante o teste. As preferências das versões anteriores continuam valendo.

## Atalhos e preferências

Na **engrenagem**, você pode ativar a minimização ao conectar e duas ações independentes para o Discord. Uma abre o Discord se estiver fechado. A outra, **Reiniciar o Discord ao conectar**, renova a rota se ele já estiver aberto. As duas vêm desligadas em instalações novas.

**Atenção** ao usar o botão de reiniciar ou ativar o reinício ao conectar. O Discord fecha e reabre sem confirmação, o que encerra chamadas e transmissões. Se ficar na bandeja por três segundos, o L Gamer força a saída. Salve o trabalho antes.

- **Iniciar com o Windows na bandeja** abre o app minimizado quando você entra no Windows.
- **Conectar à rota mais estável ao entrar no Windows** também ativa o início na bandeja. O app mede os perfis salvos e conecta apenas o Discord à melhor rota elegível. Se a rede demorar, ele repete a medição por até 45 segundos. Sem resposta válida, não inicia uma conexão. Use o menu da bandeja para cancelar.
- Só na conexão automática ao entrar no Windows, se o WireSock recusar a conexão da Jantit e a sessão for limpa, o app pode tentar uma única rota padrão da Proton aprovada no mesmo teste. Falhas de proteção ou cancelamento impedem a nova tentativa. O app não troca uma VPN ativa nem detecta chamadas em andamento.
- Abrir o app manualmente ou atualizar não inicia uma conexão. Desligar o início com o Windows também desliga a conexão automática.
- **Minimizar para a bandeja ao clicar no X** mantém o aplicativo aberto e a VPN ativa ao fechar a janela. A opção vem desligada. Para encerrar, clique com o botão direito no ícone da bandeja e escolha **Sair**. Se houver uma sessão da VPN, confirme a desconexão.

A bolinha mostra o estado da VPN na **bandeja** e na **barra de tarefas**, mesmo com o painel minimizado. **Vermelho** indica que a VPN está desligada ou sem confirmação, **amarelo** indica uma tentativa de conexão e **verde** indica que o WireSock confirmou a sessão. Passe o mouse sobre o ícone da bandeja para ler o estado. Se você fixou a mesma cópia do L Gamer, o Windows usa o botão fixado. Para usar só a bandeja ao minimizar, desative **Manter o indicador da VPN na barra de tarefas ao minimizar** na engrenagem.

Ao minimizar, clique no ícone ao lado do relógio ou no atalho fixado na barra de tarefas para restaurar a janela no tamanho anterior. Para mudar de país, desconecte primeiro. Se for mover ou apagar a pasta do app, desative o início automático antes.

## Ferramentas

Clique na **chave inglesa** para analisar o PC. A seta circular repete a análise. Cada alteração pede confirmação.

- **Plano de energia** oferece Desempenho Máximo em desktops compatíveis ou Alto desempenho quando disponível. O programa pode adicionar o plano se necessário. A troca vale para o PC inteiro e pode aumentar o consumo e a temperatura. O ganho de desempenho varia conforme o computador. **Restaurar** reativa o plano anterior e deixa o plano adicionado disponível. Em computadores com [Modern Standby](https://learn.microsoft.com/en-us/windows/win32/power/power-policy-settings), use os controles de energia do Windows.
- **Temporários do Windows** considera arquivos `.tmp` e `.temp` criados e modificados há pelo menos sete dias nas pastas Temp do usuário e do Windows.
- **Cache do Tarkov** localiza caches conhecidos do Escape from Tarkov e do BSG Launcher, inclusive na edição Steam. Feche o jogo, o Arena e o launcher antes de atualizar a análise e clicar em **Limpar**. Pastas do Arena, configurações, credenciais e capturas ficam de fora. O jogo pode recriar o cache na próxima abertura.

Confira a quantidade e o tamanho antes de confirmar. A exclusão é permanente. A limpeza ignora arquivos alterados ou em uso e não solicita elevação de permissões.

## Atualizações

Na **2.5.1 e nas versões anteriores com atualizador**, desconecte a VPN, clique na seta no topo e confirme **Baixar e instalar** uma última vez.

A partir da **2.6.0**, o L Gamer verifica o GitHub ao abrir e a cada seis horas. A seta também permite verificar na hora. O estado aparece ao lado da versão. Se a VPN estiver ativa ou houver uma operação em andamento, o app aguarda. Quando estiver livre, ele baixa a atualização, confere a assinatura do aviso e o SHA-256 do ZIP, guarda uma cópia da versão anterior e reinicia sozinho, sem pedir confirmação. Se estava na bandeja, volta para lá. A atualização não reinicia o Discord.

Se você usa o **L Discord 2.1 ou 2.3**, atualize pelo próprio aplicativo. Seus perfis, preferências e atalhos continuam válidos na mesma conta do Windows. O nome exibido muda para L Gamer. Para preservar os atalhos, o arquivo antigo pode continuar com o nome `L Discord.exe`. Quem ainda usa o RotaSolo precisa desconectá-lo e fechá-lo antes de extrair o ZIP novo.

## Privacidade e limites

- Nunca envie sua senha, arquivos `.conf` ou a pasta de dados. Cada pessoa deve gerar seus próprios perfis. O cofre usa a proteção da conta do Windows. O WireSock Free mantém uma cópia temporária sem criptografia durante a sessão.
- O app compara o IPv4 externo do próprio L Gamer pelo [ipify](https://www.ipify.org/). O DNS continua no Windows. O IPv6 pode ficar fora de perfis que só cobrem IPv4. Se a VPN cair, o Discord pode voltar à conexão normal.
- Alterar o IP não muda a região de voz nem garante acesso ao Go Live. O projeto é independente e não tem vínculo oficial com o Discord, a Jantit, a Proton, o WireSock ou a Battlestate Games.

O arquivo **COMECAR-AQUI.txt** incluído no ZIP traz as instruções para consulta offline.
