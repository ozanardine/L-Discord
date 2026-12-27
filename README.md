# L Discord

Aplicativo independente para Windows 10 e 11 x64. Usa o WireSock para direcionar o Discord pela VPN, com os demais aplicativos na conexão normal. Você pode comparar os servidores salvos e reiniciar o Discord pelo próprio painel.

**[Baixar a versão mais recente para Windows x64](https://github.com/ozanardine/L-Discord/releases/latest)**

Em **Assets**, escolha o arquivo `L-Discord-…-Windows-x64.zip`. O arquivo `latest.txt` serve para a verificação automática. Os pacotes que o GitHub chama de *Source code* contêm a documentação deste repositório.

## Primeira instalação

1. Instale o Discord para Windows na pasta padrão do seu usuário. Clique com o botão direito no ZIP, escolha **Extrair tudo** e mantenha os arquivos juntos em uma pasta local com permissão de escrita.
2. Abra **L Discord.exe**. O executável não tem certificado Authenticode. Confira a origem do arquivo antes de usá-lo. O app requer .NET Framework 4.8 e o painel integrado usa [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
3. Se aparecer **Instalar WireSock**, siga o assistente oficial. A instalação do driver e dos serviços exige permissão de administrador e pode interromper a internet brevemente. Para uso pessoal, há a [edição gratuita](https://wiresock.net/license/wiresock_eula). Deixe o L Discord controlar a VPN. A janela do WireSock pode ficar fechada.
4. Clique em **Canadá**, **Estados Unidos** ou **Países Baixos** e entre com sua própria conta [Proton VPN](https://protonvpn.com/free-vpn). Em WireGuard, dê um nome ao perfil, escolha Windows e abra a lista de servidores gratuitos. **Localizar** destaca os servidores disponíveis na página. Escolha um deles e clique em **Criar** e **Baixar**. [Veja o guia da Proton](https://protonvpn.com/support/wireguard-configurations).
5. Clique em **Concluir** para usar esse perfil ou em **Próximo país** para configurar os demais na mesma janela. Se já tiver os arquivos, use o ícone de importação para selecionar um ou vários `.conf`.
6. Escolha um perfil e clique em **Conectar**, ou dê dois cliques no perfil. Aguarde **VPN conectada**. Se o Discord já estava aberto, reiniciá-lo renova as conexões e interrompe chamadas e transmissões.

## Atalhos e preferências

Passe o mouse sobre os ícones para ver as dicas. Na primeira abertura do painel e após a importação, o app mede o ping dos servidores salvos. A estrela marca a menor mediana de três respostas. **N/D** indica respostas insuficientes. A latência no Discord pode ser diferente.

A **engrenagem** abre as preferências. Apenas a medição automática de ping vem ligada. Você pode ativar a seleção do servidor com menor ping, a abertura do Discord após conectar e a minimização automática. Ativar **Iniciar com o Windows** cria um atalho na pasta Inicializar do seu usuário. Ao fazer login no Windows, o L Discord fica na bandeja sem ligar a VPN.

Ao minimizar, clique no ícone ao lado do relógio para voltar. O botão direito permite conectar, desconectar e sair. Para mudar de país, desconecte primeiro. Se for mover ou apagar a pasta do app, desative o início automático antes.

## Atualizações

Ao iniciar, o app consulta o GitHub. Você também pode clicar na seta de atualização no topo. Quando houver uma versão nova, desconecte a VPN e escolha **Baixar e instalar**. O app confere a assinatura do aviso e o SHA-256 do ZIP, guarda uma cópia dos arquivos anteriores e reinicia o L Discord.

Quem usa o antigo RotaSolo precisa desconectá-lo e fechar a janela antes de abrir o primeiro ZIP do L Discord. Os perfis já salvos na mesma conta do Windows são mantidos.

## Privacidade e limites

- Nunca envie sua senha, arquivos `.conf` ou a pasta de dados. Cada pessoa deve gerar seus próprios perfis. O cofre usa a proteção da conta do Windows. O WireSock Free mantém uma cópia temporária sem criptografia durante a sessão.
- O app compara o IPv4 externo do próprio L Discord pelo [ipify](https://www.ipify.org/). O DNS continua no Windows. O IPv6 pode ficar fora de perfis que só cobrem IPv4. Se a VPN cair, o Discord pode voltar à conexão normal.
- Alterar o IP não muda a região de voz nem garante acesso ao Go Live. O projeto é independente e não tem vínculo oficial com o Discord, a Proton ou o WireSock.

O arquivo **COMECAR-AQUI.txt** incluído no ZIP traz as instruções para consulta offline.
