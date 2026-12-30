# Política de Privacidade

_Notchbar para macOS · BigHeadStudios · vigente a partir de 30 de dezembro de 2026_

Esta é uma cópia. A página oficial é [www.bigheadstudios.com.br/notchbar/privacidade.html](https://www.bigheadstudios.com.br/notchbar/privacidade.html).

O Notchbar é um app que roda no seu Mac. Ele foi feito para **não ter conta, não ter cadastro e não coletar dados**. Esta página descreve, por função, o que o app lê, onde guarda e o que sai do computador — e, em especial, como trata os dados do Google Agenda quando você conecta sua conta.

## Resumo

- Não há conta do Notchbar, telemetria, analytics nem anúncios.
- O conteúdo que o app mostra (música, letras, calendário, bateria, aparelhos conectados, Foco, agentes, área de transferência, capturas, downloads, som, reuniões anotadas) é lido no seu Mac e fica no seu Mac.
- As únicas conexões de rede são: a letra da música (LRCLIB), a capa da música quando a fonte é o Spotify, o idioma do assistente de reunião (baixado da Apple, quando você pede), a confirmação da licença, a checagem de atualização, o Google Agenda (se você conectar), o Shazam (só quando você pede “Que música é essa?”) e a compra (só quando você compra). Nenhuma delas recebe conteúdo pessoal além do descrito abaixo.

## O que cada função usa

| Função | Dados lidos | Onde ficam | Sai do Mac? |
|---|---|---|---|
| Player (o que o Mac está tocando) | título, artista, capa, posição, app de origem (Now Playing do macOS) | só em memória | Não |
| Letras | artista, título, álbum e duração da faixa | cache local de letras | Sim: só esses quatro campos, para lrclib.net (desligável em Mídia) |
| Spotify / Música (Automação) | volume, fila, favoritos do app escolhido | só em memória | Só a capa da faixa: ela é baixada do endereço que o Spotify informa, sem nenhum dado seu |
| Volume e brilho, bateria, aparelhos conectados, Foco, limpeza do teclado | nível de volume/brilho, carga, modo Foco ativo e, do que você conecta por Bluetooth, USB ou na entrada de fone, o nome, o tipo, o fabricante, o endereço e a carga | só em memória | Não |
| Agenda (calendários do macOS) | título, horário, local, link e notas dos eventos dos calendários que você escolher, para montar o lembrete e a aba Hoje | só em memória, enquanto o app roda. Se você anotar uma reunião, o título e os convidados dela ficam nas notas | Não |
| Agenda (Google, opcional) | lista de calendários e os eventos das próximas horas — veja a seção abaixo | eventos só em memória (o título e os convidados de uma reunião anotada ficam nas notas); um token de acesso no Keychain do app | Sim: pedidos de leitura ao Google, em seu nome. Nada vai para a BigHeadStudios |
| Licença | a sua key, um identificador do Mac (hash, não o número de série), o nome do Mac e a versão do app | Keychain e preferências | Sim: para o servidor de licenças da BigHeadStudios, para confirmar a ativação |
| Atualizações | nenhum dado pessoal | — | Sim: uma consulta diária ao arquivo de versões no GitHub |
| Agentes do Claude Code (opcional) | os eventos que o Claude Code passa aos hooks: pasta do projeto, ferramenta em uso, o comando/arquivo de um pedido de permissão, o fim da resposta | cada evento é um arquivo temporário em `~/Library/Application Support/Notchbar/agents`, apagado assim que o app lê; o resto só em memória | Não |
| Limite do Claude (Limitbar) | os números do `current.json` que o Limitbar grava no seu Mac (percentuais, horários de reset, nomes das contas) | só em memória | Não |
| Copiados (opcional, desligado por padrão) | o que você copia (texto, links, arquivos, imagens); ignora o que vem marcado como senha e cópias em gerenciadores de senha | só em memória — some ao sair do app | Não |
| Capturas e downloads (opcional) | os arquivos novos dessas pastas (só o caminho e a miniatura) | caminhos nas preferências, como a Prateleira | Não |
| Câmera e microfone em uso | se estão em uso e o nome do app que usa | só em memória | Não |
| Assistente de reunião (opcional, só quando você manda) | a sua voz, pelo microfone, e o som da chamada; o título e os convidados do evento, se a Agenda estiver ligada | o som vira texto no próprio Mac e não é gravado. A conversa em texto, as suas perguntas e as notas ficam em `~/Library/Application Support/Notchbar/Meetings`, até você apagar | Não: a transcrição e as respostas são feitas no Mac, pelo ditado da Apple e pela Apple Intelligence (o macOS pode baixar o idioma) |
| Mixer, equalizador e barras do som (opcional) | o áudio do Mac, processado em tempo real | nada é gravado | Não |
| “Que música é essa?” (sob pedido) | alguns segundos do som ambiente, pelo microfone | nada é gravado | Sim: uma assinatura do áudio (não o áudio) para o Shazam da Apple |
| Compra por Pix ou cartão (só quando você compra) | o seu e-mail, um identificador do Mac (hash) e a versão do app. Até a versão 2.5, se o pagamento automático estiver fora do ar, também o comprovante do Pix que você anexa (foto ou PDF) | no servidor de licenças da BigHeadStudios e no Mercado Pago, que processa o pagamento | Sim: para o servidor de licenças e o Mercado Pago. Você paga no app do seu banco ou na página do Mercado Pago; o Notchbar não vê dados bancários nem do cartão |
| Tradução da letra (opcional) | as linhas da letra | — | Não: a tradução é feita no próprio Mac (o macOS pode baixar o idioma) |

## Google Agenda (Google Calendar API)

Conectar o Google é opcional. Quando você conecta, o Notchbar pede ao Google a permissão **“Ver eventos de todos os seus calendários”** (escopo `calendar.readonly`) e usa esses dados **apenas** para:

- mostrar a próxima reunião no notch (título, horário, serviço de vídeo) e o botão Entrar com o link do evento;
- listar os eventos do dia na aba Hoje;
- preencher o título e os convidados das notas, quando você manda anotar uma reunião;
- deixar você escolher, nas configurações, quais calendários entram.

**O Notchbar nunca cria, altera, remove nem responde eventos.** Os dados do calendário ficam somente na memória do app enquanto ele está aberto. A única exceção é o título e os convidados de uma reunião que você decide anotar: eles ficam nas notas, no seu Mac, até você apagar. Nada disso é enviado à BigHeadStudios nem a terceiros, usado para publicidade ou para treinar inteligência artificial, nem lido por pessoas. Fica guardado também o **token de acesso** do Google, no Keychain do seu Mac, para o app sincronizar sem pedir login de novo. “Desconectar”, nas configurações, apaga o token e revoga o acesso no Google; você também pode revogá-lo em [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

O uso de informações recebidas das APIs do Google pelo Notchbar segue a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), inclusive os requisitos de **Uso Limitado** (Limited Use).

## Assistente de reunião

O assistente só ouve quando você manda, e um ícone no notch mostra que ele está ouvindo. Ele pode perguntar se você quer anotar quando um app de chamada abre o microfone, mas nunca começa sozinho. Quando a chamada acaba ou ninguém fala há 10 minutos, ele pergunta se pode parar e, sem resposta em 1 minuto, para.

As notas guardam o que outras pessoas disseram. **Avise quem está na conversa antes de anotar**: em alguns lugares isso é exigido por lei, e a responsabilidade é de quem anota. O texto fica só no seu Mac; a BigHeadStudios não o recebe e não tem como lê-lo. As notas são escritas por inteligência artificial e podem ter erros.

## O que não fazemos

- Não vendemos, alugamos nem compartilhamos dados pessoais.
- Os apps não usam cookies, rastreadores nem identificadores de publicidade (o site usa só a medição descrita em “No site”).
- Não guardamos cópia dos seus calendários, músicas, mensagens ou reuniões.

## Dados da compra e da licença

O servidor de licenças guarda o e-mail da compra, a key, os pedidos, o número do pagamento, os comprovantes (quando você envia um), os Macs ativados e, quando dá para saber, o anúncio ou o site que trouxe você. Usamos esses dados só para conferir pagamentos, ativar e reativar a licença, dar suporte, saber quais anúncios funcionam e cumprir obrigações legais. Eles ficam guardados enquanto a licença existir e pelo tempo que a lei exigir para comprovar a venda. O servidor roda na Cloudflare, que só armazena e processa esses dados em nosso nome. Os nossos e-mails saem pelo Resend: a sua licença, para o e-mail da compra, e o aviso de venda, com esse e-mail e os dados do pedido, para nós.

Quem processa o pagamento é o Mercado Pago. Ele recebe de nós o e-mail da compra, o produto e o valor, e trata os dados do pagamento conforme a [política de privacidade dele](https://www.mercadopago.com.br/privacidade). Os dados do cartão são digitados na página do Mercado Pago e não passam por nós.

## No site

O site bigheadstudios.com.br usa o Microsoft Clarity para entender como as páginas são usadas e melhorá-las: cliques, rolagem, mapas de calor e gravações da navegação, junto com tipo de aparelho, navegador, país aproximado e página de origem. O Clarity grava cookies próprios no navegador (como `_clck` e `_clsk`), e os dados são tratados pela Microsoft conforme a [Declaração de Privacidade da Microsoft](https://privacy.microsoft.com/privacystatement). Não usamos isso para anúncios nem para identificar você, e o que for digitado em campos fica mascarado. A base é o legítimo interesse de melhorar o site; para não participar, use um bloqueador de rastreio no navegador ou bloqueie cookies deste site. Vale só para o site: os apps não usam o Clarity nem nada parecido.

Também contamos, no nosso servidor e sem cookie, as visitas, os downloads e os links enviados para o Mac, junto com a origem: o anúncio, o post ou o site que trouxe você. Essa contagem não diz quem visitou. Para saber se um anúncio virou compra, guardamos por até 15 dias o nome do anúncio ao lado de um código feito a partir do seu endereço de internet (IP), nunca o endereço em si. Se uma compra sair da mesma rede nesse prazo, o nome do anúncio fica anotado no pedido. A base é o legítimo interesse de saber quais anúncios funcionam. Para não participar, ligue no navegador o Global Privacy Control ou o “Não rastrear”.

Se você chegar pelo Instagram ou pelo Facebook, podemos perguntar se é possível avisar a Meta quando você baixar o app. Só com o seu “sim” a página carrega o Pixel da Meta, que grava cookies próprios e segue a [política de privacidade da Meta](https://www.facebook.com/privacy/policy/). Para voltar atrás, apague os dados deste site no navegador.

## Seus direitos

Pela Lei Geral de Proteção de Dados (LGPD), você pode pedir para saber se temos dados seus, recebê-los, corrigi-los ou apagá-los, e revogar o que tiver autorizado, como o acesso ao Google Agenda. Os dados que a lei nos obriga a manter, como o registro de uma venda, são guardados só pelo prazo legal. Escreva para o e-mail abaixo; respondemos em até 15 dias.

## Seus controles

- Cada função é um interruptor nas Configurações do app; desligar apaga o que estava em memória.
- Permissões do macOS (Calendários, Acessibilidade, que no macOS 27.3 se chama Ignorar Proteção do Sistema e dos Apps, Automação, Bluetooth, Microfone, Gravação de áudio do sistema, pastas Mesa e Downloads) podem ser revogadas em Ajustes do Sistema › Privacidade e Segurança. Configurações › Permissões, no app, mostra o estado de cada uma.
- Reuniões anotadas: cada uma pode ser apagada na seção Reunião, e todas de uma vez em Configurações › Reunião › Apagar todas. Desligar a seção não apaga as notas.
- Agentes: Configurações › Agentes › Desinstalar tira do `~/.claude/settings.json` só as linhas que o Notchbar acrescentou.
- Para remover tudo: desinstale os Agentes (se instalou), apague o app, a pasta `~/Library/Application Support/Notchbar` e o cache de letras em `~/Library/Caches/Notchbar`.

## Mudanças e contato

Se esta política mudar, a data no topo é atualizada e a versão nova fica nesta mesma página. Dúvidas ou pedidos sobre seus dados: [andre@bigheadstudios.com.br](mailto:andre@bigheadstudios.com.br). Veja também os [Termos de Uso e Licença](https://www.bigheadstudios.com.br/termos.html).

---

© 2026 BigHeadStudios. Notchbar é um app independente, sem afiliação com a Apple ou o Google. Google Agenda e Google Calendar são marcas da Google LLC.
