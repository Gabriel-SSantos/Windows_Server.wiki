# WINDOWS SERVER 

## Introdução 

Este é um trabalho da disciplina de redes de computadores II, ministrada pelo professor [Paulo Henrique S. Barbosa](https://github.com/agenteph). O objetivo do trabalho em questão é o desenvolvimento de um servidor usando o windows server, oferecendo os seguintes serviços IIS (web) & FTP, Compartilhamento de Arquivos, Impressoras, DHCP, Active Directory (AD DC) & Acesso do Cliente. 

O servidor foi feito usando o windows server 2016 via máquina virtual. 

Aluno: Gabriel da Silva Santos
Disciplina: Redes de Computadores
Instituição: Instituto Federal de Educação, Ciência e Tecnologia do Maranhão 


## Máquina virtual  

Será usada a Virtual Box-7.0.16 
 
### Criando a máquina virtual 

Nomearemos de windows server 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/421ecbe9-4c92-4445-ab73-3e097a7c8097)

Próximo 

Definiremos o usuário 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/797b6904-a1db-471a-906e-ee913ccabce2)

Próximo 

Configuraremos o hardware memória e processadores 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/fdce17c3-4a0c-4cba-bf94-e9c73b834113)

Próximo 

Vamos usar o espaço recomendado (Não que a máquina final chegará neste tamanho)
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/ea765513-eed2-4ba6-9e0f-4c84bcdfb440)

Próximo 

Um breve resumo e finalizamos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a10d8a16-0037-4024-a599-58a3c0db6af7)

Ela iniciará automaticamente, caso não, dê dois cliques nela 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/9995b6ec-a9d5-416c-b4da-b2744108681c)

Ela começa o processo de instalação do windows 

Passarei pelas telas mostrando o processo
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/bc71bd82-ebd6-4ec4-9ac1-3740fcbe882b)

![Captura de tela de 2024-05-16 15-04-14](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/80d86ade-2e22-43ae-b816-33c97ac3e964)

![Captura de tela de 2024-05-15 14-38-36](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1bbe679b-6296-4d1d-a5bc-328fe5e02240)

![Captura de tela de 2024-05-16 15-05-43](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/d963ea86-c798-48d9-951c-23604c09d8eb)

![Captura de tela de 2024-05-16 15-07-49](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/7828e398-3ebb-4b00-ac37-8557fc4d12db)

![Captura de tela de 2024-05-16 15-08-15](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2cf6bbce-6137-45e1-9501-61302597c41f)


### Conhecendo o ambiente 

![Captura de tela de 2024-05-16 15-09-43](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e51771ce-30bd-4897-962d-131c190ac5a3)

Menu, temos uma parte importante, Server Manager, será onde configuraremos os nossos serviços 

![Captura de tela de 2024-05-16 15-09-52](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/fe5002f5-a100-49c1-b562-133e9ade8982)

Será o local em que trabalharemos, ele abre automaticamente ao ligar a máquina, mas caso não ou caso seja fechado, pode ser encontrado no Menu. 

## Configurando os serviços 

### IIS e FTP
#### Introdução 

O IIS contém vários componentes que executam funções importantes para as funções de servidor Web e de aplicativos no Windows Server® 2008 (IIS 7.0) e no Windows Server 2008 R2 (IIS 7.5). Cada componente tem responsabilidades, como ouvir solicitações feitas ao servidor, gerenciar processos e ler arquivos de configuração. Esses componentes incluem ouvintes de protocolo, como HTTP.sys, e serviços, como o serviço WWW (Serviço de Publicação na World Wide Web) e o WAS (Serviço de Ativação de Processos do Windows).

Fonte: https://learn.microsoft.com/pt-br/iis/get-started/introduction-to-iis/introduction-to-iis-architecture#introduction

O FTP (File Transfer Protocol) permite que desenvolvedores de sites promovam mudanças de maneira conveniente e segura, mesmo que você tenha que transferir um grande número de arquivos. Em português, ele se traduz como Protocolo de Transferência de Arquivos.

Fonte: https://www.hostinger.com.br/tutoriais/ftp-o-que-e-como-funciona 

#### Instalação 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c4d060e8-fc8c-4459-9974-d27012caa1e2)
No final da instalação clicaremos em close 
 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/450142ce-e3b1-45e3-9c99-6a3d65e7aa16)

o serviço já fica disponível

#### Configuração 

Após isso vamos até o menu ferramentas (tools) 
E procuramos por
![Captura de tela de 2024-05-16 15-47-30](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/876ca5f7-5fe1-44d2-8091-a945f97d1551)

E procuramos por Internet Information Services (IIS) Manager, clicamos nele e abrimos a tela de configuração do serviço 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2a999898-3b87-43d1-bcd7-c10415714b1b)
Nela já podemos ver o que está funcionando, o servidor web localhost por exemplo. 

Prosseguiremos nas configurações 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c80b49d2-d48c-4631-9660-0d93e3339ede)
Podemos do lado esquerdo, verificar os conjuntos de aplicações (Application Pools), e as páginas web que estão no servidor local 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/ed76375f-ea5e-4afb-aeb1-adbb0480dd43)
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/bbcec4bf-8240-4be8-a835-473c2dffaa08)

Clicando em cima da página web, temos acesso à alguma ações 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/7d3dcd5c-960e-4eb3-9265-fc3ecaa45be7)

Para habilitar mais ações devemos ir até as configurações do servidor que fica no lado esquerdo
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1acb19e2-7303-43fc-bd99-36a683913568)

Habilitaremos o FTP Authentication 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/4a421ddf-b60e-44f7-bf3d-63a746515762)

Clicamos em cima e depois em enable
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/0cb6b4e1-37b5-4ebc-80a5-f86ab423ee51)

Agora ele restringe o acesso à pasta 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/9420b653-d12a-4a39-91e9-9acb4f3d82be)

Voltaremos e colocaremos as Regras de Autorização 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/8454d6d8-d06f-4881-826f-d29d3fd9a9f0)

Em actions, lado direito da tela, podemos adicionar as regras de permissão ou negação.

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2af42b81-c0c0-4245-ab3a-fc7a39fdc8e7)
Nela podemos definir autorização para todos os usuários (all users), todos os usuários anônimos (All Anonymous Users), somente um usuário ou grupo específico (Specified roles or user groups) ou somente um usuário específico (Specified users).
Podemos dar a permissão para leitura ou escrita.
Não alteraremos nada aqui

Voltando para as configurações, podemos configurar visualização do diretório (FTP Directory Browsing) 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/04299222-3754-4009-9d9e-d0dd45bcda84)

Podemos ver também o Support Firewall
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/8de887f6-636b-4035-837c-bbb5d5ddb17d)

Nele pode ser configurado as portas e o endereço de acesso do firewall
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/3e7afbc7-4dd8-4034-b527-480988ad2e34)

Podemos ver Domínios e Endereços permitidos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e5321aa1-36e9-49f3-b033-6d176caefd87)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5e493091-ea14-439e-8220-e25f44eed0a3)
Clicando em Add allow entry especificamos quais ip's podem acessar os servidor FTP.
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e7c81541-e766-4a01-b155-48522d986bfe)
Nesse caso foi inserido os ip's da rede local 
Isso auxilia na segurança, restringindo o acesso apenas para apenas algumas máquinas.

Após isso podemos criar uma regra de negação, clicando em add deny entry, segue o mesmo modelos, mas negaremos qualquer ip que não esteja na faixa permitida.
No fim ficará assim:
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5d515a1f-eb06-4877-a369-3c9b30e47cbd)
Atente-se que primeiro devemos por a regra de permissão e depois a regra de negação.

Voltando para a tela de configurações, podemos ver o FTP Logging
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/aa53a662-c961-4b17-81f0-f3dcfdf85dfa)

Aqui temos acesso ao diretório de logs, podemos selecionar o padrão de logs que queremos, podemos alterar a frequência que um novo arquivo de log é criado, será definido para a cada hora e marcaremos a caixa que fará ele usar o tempo local 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c320ed43-504d-45f9-be12-ecf1ad231c24)

Voltando à tela inicial, veremos restrições de logon 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a0aed175-0c73-4afb-8601-19aa40c8163d)

Aqui podemos definir o número de tentativas de login, o período de tempo em segundos após as tentativas e marcar se queremos negar o ip de quem errou 2 vezes ou registrar em um log somente.
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5ff061fc-bfcd-4e64-a989-3521c9986f1e)
Deixaremos assim, em action, no lado direito da tela, clicamos em apply e voltamos ao início. 

Vemos mensagens do FTP
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/61b1136d-1c35-4f27-a1cc-9e8c8129ebe1)

nele podemos escrever mensagens para banner, boas vindas, saída, quando atingir o máximo de conexões 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/638157d9-d3ff-4abc-a671-3d737d609cac)
Clicamos em apply e voltamos ao início
  
Temos o filtro de pedidos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/041425de-656e-48ab-a1ac-79581ba6f8dc)

Em action podemos definir tipos de arquivos permitidos ou negados 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/3eb6790c-636c-4945-b5d6-179ea2449cf1)
Escrevemos o nome da extensão e clicamos em ok

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/55965442-1d53-4bd9-9c54-3a31b633574d)
Existem outras regras que podem ser adicionadas, basta navegarmos e configurar cada um com sua especificação, não se fará necessário para este trabalho. 

Voltamos ao início e temos o as configurações do SSL
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2271a1dc-2877-4385-907f-08c98e76d715)
Nela podemos adicionar um certificado, não será necessária para esse projeto, voltamos ao início.

Temos o isolamento de usuário
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/ddc9f5e2-9b67-440c-8321-9f2f01c4efea)

Aqui podemos definir a pasta que o usuário irá acessar
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/23067ee2-8cd5-4902-a764-d5b5952f8d1f)
Essa configuração depende do ambiente de trabalho, no nosso caso podemos deixar a opção padrão. 

Com isso concluímos o FTP 

Em IIS, começamos com Autenticação 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e0d33dcd-8e6c-4129-81c2-18ce8bc43769)
Por padrão estará habilitado a autenticação anônima, nós habilitaremos a autenticação básica e a autenticação do windows 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5dde494f-961d-4ecc-bc24-b58c1d49cb28)
Clicamos na autenticação e depois em Enable em actions. 
Isso oferece mais segurança quando o usuário foi acessar determinados lugares 

Em regras de autorização 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/46394ba6-965f-444f-a720-688b74978320)
Assim como no FTP definimos as pessoas ou grupos que podem ou não podem acessar determinados serviços 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/03b714e7-af48-467e-bee5-5bd2816cd7be)

Em compressão 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/3a116dc9-2228-4e8e-a24c-d62cb155b1ae)
Trata-se da resposta do site, sua configuração pode melhorar a performasse, nos deixaremos padrão 
 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/3f2f5489-c8a1-4455-b3ff-027ad8f64aef)

Em documento padrão 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6607370f-b754-4961-9dd4-0a4b275ea2e5)

Podemos ver quais os tipos de arquivos são aceitos no servidor web
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/439ae5dd-d04f-4682-8284-672e49ed6ccb)

Não mexeremos em nada 

Em navegação de diretório 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/268f6e67-64a7-4935-85e5-f62d4c46cea1)

Podemos configurar como as pastas de diretório aparecerão no servidor web, nessa configuração ele vai restringir o acesso há pastas sem arquivo index, vamos deixar como está 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/9e80f4d7-b332-49ea-a31f-38b607b6135c)

Em página de erros 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/addc9914-0f24-4998-a668-155399f94863)

Nos dá a opção de customizar as páginas de erro
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/46558c22-8e09-49be-9582-9877e1085fe5)
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c2373f9d-ad30-4a63-8483-328584186d82)

Nas páginas podemos configurar alguns sites proibidos de serem acessados e emitir o erro correspondente.

Em regras de rastreamento de solicitação com falha (failed request tracking rules) 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/45ce8056-ec6f-42e3-8ed3-3fecef5ccb87)

Iremos em action e clicamos em add

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/cf3d4c88-cab9-4343-994f-b69692b574f1)
Next

Definimos o código de status 404 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b119f927-a0a4-4ac7-aefc-a5e900f71533)
Next

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/10a64979-abdc-489f-9110-e931d2f3a924)
Finish
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/79c7db7b-3ab0-41ea-b0a7-ac8d58adbced)


Em mapeamento 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5afda82a-b45f-4d7f-8ae4-feb443aca4d6)

Não mexeremos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/684bbf57-f267-419b-af18-f0e6ad0a63ad)

Em redirecionamento HTTP

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1b405fd0-e61e-479e-a82a-ccbf63de05e7)

Podemos definir um redirecionamento baseado no que está sendo acessado, não mexeremos pois não é muito prático
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/33bfed44-1c78-445a-aa36-38c0cbd0c36a)

Em cabeçalhos de resposta HTTP, não mexeremos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/8aed00ae-b86c-4b32-80f2-b44d963b849a)

Em endereço Ip e restrição de domínio 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/904ea118-cc47-428d-8d37-21ed203242a1)

Trata-se dos ips de bloqueio e acesso, adiciona-se as mesmas configurações do FTP
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/89d6c8ad-6859-44e6-818b-7a77e1590d72)
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/23320d0f-f41b-4174-aa64-7577b45d2e23)

Em logging 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/cfff0409-c7d0-4462-84a2-fb5766a1fd82)

Semelhante ao FTP 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1835661c-f0e4-46af-a9a2-26bf0f58b13e)

Em MIME types 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/8f08893c-7a2e-48e6-9bb7-643f5e894a88)

Vemos os arquivos que são reconhecidos, na página, pela extensão 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/f63d0ce8-36d5-4349-a2b8-9dc335c5498e)
Não adicionaremos nenhum 

Em módulos, não mexeremos, mas lá podemos adicionar novos documentos reconhecíveis 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6ee9bfcd-7550-4631-9e04-637ab767f63e)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/bf72ffdd-6cb3-4892-9613-e3f299caba84)

Em cache de saída 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/755108c0-87cb-42d7-8ec8-dd6b2aa28a7d)

Podemos configurar a extensão, o tempo de monitoramento
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/38beb221-b2d6-455b-8c30-6ef4fb22ae7b)

Não mexeremos 

Em filtro de pedido 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1992ee4a-a34a-4643-bdfc-bb55f1392498)

Podemos fazer alguns bloqueios 
Neste exemplo, o bloqueio de extensões 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/fcf8fb96-3ab8-44e4-a497-cb84f12255f6)

Em certificados, não mexeremos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/7d4738a0-6f2b-4fc6-af5d-7d09c80cd916)

Em processos de trabalho, vemos os processos do servidor web, podemos fazer monitoramento de acesso 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/eea2832b-7356-4f4b-a9e8-54138a4283c4)

Nos 3 últimos deixaremos as configurações padrão 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/21f9dd36-7644-4f01-a1b1-68dd5914d7bd)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/51ae78b8-3523-48a8-8c5c-e34d49754815)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a2d5986f-8c8f-4668-910e-660d18a99557)

Com isso temos todas as configurações de serviço web que o windows oferece. 
Podemos dar um restart e fechar a janela  
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2936f2e6-3021-4e93-8670-c7b905f2a7fe)


![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/ad89adf8-40f5-4e9d-b3f3-915cc02270d4)

###Servidor de Arquivos

Voltando para instalar um novo serviço, repetimos o procedimento 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/043ef217-f5e8-4808-87fe-7f1b0f73bdc6)

Apertamos Next nas telas seguintes até Server Roles 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/ab082dc6-1d78-4b36-9696-b91533c7696b)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/925754f6-12aa-45c7-bd72-c5fd190f3bb8)

Procuraremos pelo serviço File and Storage Services e seguiremos conforme a marcação 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/882b7280-c724-4ceb-a699-2a7037858320)

File Server para gerenciar pastas compartilhadas e permitir o acesso remoto partir da rede

File Server Resource Manager ele gera um app com ferramentas de gerenciamento 

Os outros recursos são baseados em sistemas de arquivos distribuídos, marcamos apenas os de servidor de arquivo natural.

Podemos seguir até a tela de instalação, apertando em Next para as telas que aparecerem.

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/62c19b91-03cd-498f-ba49-2debe0fd7cb0)
Clicamos em Install

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/0c786bae-fac4-47cf-adeb-925ae12ac447)
Terminada a instalação, clicamos em close e partimos para configurar o novo serviço 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/fb7c6809-60d2-4666-af41-7c9c957270e3)
Em file and Storage Services podemos configurar 
Aqui podemos criar pastas compartilhadas 

Em tools podemos encontrar o File Server Resource Manager que foi instalado 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/830fa52c-581f-49fb-953c-6d20e5906b3d)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/23c83c2e-32c6-4058-8ee8-78785160a9ec)

Podemos gerenciar melhor as permissões, quanto de espaço, quais arquivos podem ficar, quais extensões podem ser adicionadas.

Podemos ver nesse exemplo, aqruivos proibidos de serem adicionados nas pastas do servidor 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b52c138d-565a-44d5-88b9-25fc80799d64)

Clicando com o botão direito em um dos bloqueios, podemos editar as propriedades 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a144b185-303a-4495-abb3-740f1dacaefc)

Uma delas, em report nos permite habilitar a emissão de relatórios, marcaremos todas as opções 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/24025afa-6292-41f8-bc46-282aaf171219)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b7780fa8-769c-46d6-9929-5f306cb0bf73)

Finalizado, clica em Ok
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/06b10fdd-d19d-478a-80f8-56de87f315e2)

Na janela que aparecer marca a opção de aplicar para todos, depois Ok
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/ac92ce06-c993-4cf6-a57d-8f8420b0f7b7)

Em Storage Reports Management 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/756ddd4a-6329-4622-a4f0-a2245e3f290a)

Podemos ver o acesso dos usuários aos arquivos, uma funcionalidade útil em ambiente de produção.

Podemos fechar essa tela e voltar, vamos criar as pastas compartilhadas
Clicamos no link azul 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/691027b8-bfd4-4352-98de-9b025e97c11b)

Na nova janela, escolheremos SMB Share - Avanced 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/49221691-12e5-4f78-af62-d14afc71c6dc)
Next

Na página seguinte ele pede para indicarmos a pasta que será usada, podemos indicar o volume em caso de aplicação real, recomenda-se usar um volume externo para usar como backup dos dados que será gerados no servidor
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/bdbd391d-c0b4-4f03-8b70-22bdf3585155)

Nós iremos indicar um caminho
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/4eadc970-6eb5-4167-9ef4-5d1d540a01d8)

clicando em Browse podemos acessar as pastas 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c0c3c331-3646-41b1-8a5c-280b02cd463d)

iremos criar uma pasta específica para ser compartilhada 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/9dd8c36f-0430-4f22-95b7-992b569ad4ce)
Selecionaremos ela, após isso, Next

Ele  mostra o nome, nós dá a opção de escrever uma descrição, mostra o caminho e o caminho de compartilhamento remoto. Next
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/9c5bc31b-22aa-4d34-ae6f-49a29a19af6b)

Na tela seguinte deixaremos marcado o cache e a criptografia 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e9819e17-6ff2-47ea-b0c5-f9f12d7aa9a4)
Next

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/27eab5e8-f89c-4e31-9ef1-08469063dab1)
Aqui ele mostra as permissões de leitura, escrita e execução de pastas de cada grupo, por uma questão expansiva, alterar os grupos permitidos.

clicamos em Custumize permissions
Desfaremos as configurações clicando em disable inheritance
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/9a324369-8e07-4488-ac60-d4e44cdd02b6)

Clicamos na segunda opção
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/fb812caf-0e58-44d2-9015-386e8eeb6627)

Deixando deste jeito
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/161471fd-773a-468e-9f2b-06e589d00a3d)

Agora adicionaremos as permissões corretamente, clicamos em add
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/476363c4-abeb-49c5-b75e-a46d673ad3cd)
select a principal
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a7739803-392f-46f8-92a0-c399aa4e9bc9)
advanced
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/3879d90a-44bc-40e5-b1b5-1160affbc8f6)
Find Now
Procuraremos por administradores e clicaremos em OK
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/d48ebb43-6682-4d9f-ad4d-757a8c1959e4)

Novamente, OK
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/9acb5b43-2796-4439-9da1-756f4dce56b5)

Marcaremos a opção full control e clicaremos em OK, finalizando dessa forma
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/485ada1a-de43-4dba-bb52-6f278a572923)

Agora repetiremos o processo para os outros, adicionaremos users 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/01ecbef0-8aca-430f-8389-78d4165d4ffc)

Com permissão total 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/7e969576-5ee4-477f-9e9a-62664f49e574)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/15d726bd-3de3-4fc0-b30c-e1f40683117b)
Daremos agora apply e OK, finalizando dessa forma 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/26626f26-2dfd-4efc-b610-f8eea4c0c370)
Next
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/7d72cd1c-7788-40bb-86c4-f609062b0a84)
Não mexeremos aqui, Next
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/d97908e6-bf4b-471e-b8e8-54467121f217)
Aqui podemos definir as quotas, mas não mexeremos, Next
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a50667b8-dcee-40cb-a418-20a9e51051fb)
Um resumo do que foi feito, clicamos em create

Finalizando dessa forma 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/aa755f88-4955-403a-a79f-6c2629cfe200)
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2873c159-cffb-4081-b8a9-fcc5836ebd3e)

Agora precisaremos repetir esse processo para outras pastas do nosso servidor, clicando com o botão direito do mouse, faremos uma New Share
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/bc7002c1-6494-4ca3-a68f-d8cb1b284527)
O processo será semelhante
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c3e4866e-135e-48fa-91f5-cf7fe93932f9)
Criaremos uma pasta dentro de COMPARTILHADA, a pasta do setor de T.I.
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6e80a0a4-a851-4a23-a6d9-eb49dd3881dd)
Nessa tela faremos outra customização 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/4937bd48-5853-40a7-8caa-2642cf03f179)
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/273e2e0d-d357-4a1b-b557-d5b0c80d18d8)
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/f001c4ad-091f-4be2-8a4d-299470bb8395)
Deixaremos somente a administração, com acesso total
terminamos T.i.
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5bc64163-65ee-41e9-b3e5-bcce242d6560)

Acessando o diretório, iremos em COMPARTILHADA e criaremos uma pasta RECEPCAO 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/aac54a0b-7d81-41ce-b3fc-23151eba6445)

Em tools, acessaremos o File Server Resource Manager
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b731cc6a-3192-42cf-bb8f-bd5b3db20631)

Vamos até File Screens 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/bc5c32e5-e9be-499a-b705-bf09c5f6cd52)
Depois do outro lado em Create File Screen
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/78cdd671-8975-4e3f-9f98-d6412893b5d8)

Vamos configurar alguns bloqueios na nossa nova pasta, indicaremos o caminho correto 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/7dfc6eba-df9c-4aa4-b601-77bfafa5f362)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c1d51717-753a-4450-b9dd-604ad6280d56)

marcaremos estes três bloqueios 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/aaa5bf8a-4c42-4bfa-b068-9d2e154b4fbc)

Depois vamos em event log
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/f8971f40-1ec2-4712-a1a9-c893bb10571f)
Deixaremos assim
Depois em Report
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/11c7929e-aeeb-4e31-a151-e8c792783528)
Deixaremos assim com todos os relatórios marcados 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/db0b691d-57eb-4ff6-ac34-66dfaa7e6b7b)
create

Ele pergunta se desejamos salvar o modelo
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/f7b956a3-7e56-433b-af78-156c233ff981)
Nomearemos e damos OK

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2b23209e-b491-418d-aeb7-e51a58277420)
Configuramos algumas medidas de segurança, impedirá que essa grupo acesse/baixe determinados arquivos  

Terminamos as pastas compartilhadas

### Servidor de Impressão e Documentos 

#### Introdução 

Um servidor de impressão, conhecido também como "print server", é um dispositivo ou uma aplicação que conecta uma ou mais impressoras a uma rede de computadores. Isso facilita o acesso dos usuários da rede às impressoras, permitindo a execução de trabalhos de impressão de maneira eficiente e ordenada.

Fonte: https://www.datastorage.com.br/post/servidor-de-impressao-ou-print-server#:~:text=Um%20servidor%20de%20impress%C3%A3o%2C%20conhecido,de%20maneira%20eficiente%20e%20ordenada.

#### Instalação
Vamos adicionar mais um serviço

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6bdd7c61-b075-41cf-98f0-86bd216e2bea)

Escolheremos Print and Document Services 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b8360438-f0af-462c-9a13-07a152a3ae04)

Esse é o servidor de impressão, ele montará um serviço que centralizará as impressoras, com isso ele manterá uma cache de impressão, os drives da impressora ficam no servidor, centralizamos os dados de impressão. 

Aparecerá esta tela informando que vamos precisar adicionar mais recursos, clicamos em Add Features e continuamos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a90a61f6-278e-4620-b22c-ad9d938df3c4)

Podemos dar Next até esta tela: 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/d347c073-7221-42fe-9052-77886894dcbd)

Aqui podemos marcar algumas regras de serviço para a impressora, por exemplo scanner enviado para o servidor, imprimir pela internet, etc. Deixarei marcado somente o Print Server. 
Next. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/fdee88cf-e6e6-4a09-bf86-cec1bd95e189)
Aqui vamos exportar as configurações

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b1090947-a119-4b17-a201-f65b337e1fa0)

Clicamos em Install 

Ao terminar teremos um novo serviço 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/13c1b4c3-7c57-4634-afab-ac6f043d331f)

#### Configuração 
Vamos configurar agora! 

No menu tools procuramos por Print Management 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/733a0b71-5d50-4609-aba8-79500b404005)

Aqui podemos gerenciar e configurar o serviço de impressão 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/f92849ea-ae2b-4203-b8f3-6fb662328933)
 
Basicamente não precisamos fazer mais muita coisa, vamos ilustrar como seria adicionar uma impressora
Clicamos em Printers

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/0f07fff9-dd30-44fe-a504-093becf79e48)

Clicamos com o botão direito e depois em Add Printer... 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/4f008c0a-0cf3-4a83-8cc9-86a7ce0a25c4)

Podemos escolher de que forma vamos adcionar a impressora. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c8188c3f-92f4-42a1-b303-f1307470c48b)

Instalamos o drive 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/fee29265-94b5-4d2b-af30-cd48d0b7680b)

Next

Indicamos qual o modelo da impressora 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e963095b-7d21-4d8d-9e57-90b4c3ada60f)
Next

Nomeamos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2345cb87-1a22-4f84-8431-f0cd0060622e)

Next

Um resumo 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/76456983-dee3-40e1-9c17-347a52cb6d72)

Next

Finish
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/10df8440-9593-46ea-8eb4-27a3ad465ab7)

Caso uma nova impressora seja adicionada na rede desse servidor, os drives já estão aqui
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/08c6e270-c7ba-4fdf-9df1-9c1e06f64920)

### DHCP 
#### Introdução

O protocolo DHCP é um protocolo de cliente/servidor que fornece automaticamente um host IP (Protocolo de Internet) com seu endereço IP e outras informações de configuração relacionadas, como a máscara de sub-rede e o gateway padrão.

Fonte: https://learn.microsoft.com/pt-br/windows-server/networking/technologies/dhcp/dhcp-top

#### Instalação

**Aviso** Deve-se ressaltar que não pode haver dois serviços DHCP numa mesma rede, portanto, desconecte-se da rede de internet para evitar que os pacotes DHCP sejam transmitidos para ela. 

Você pode desconectar o cabo de rede ou desconectar nas configurações da máquina virtual.

Voltamos seguindo o mesmo procedimento para instalar o serviço

Aqui escolheremos o DHCP Server
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/4a8daead-843e-4809-9e74-7c638c44b512)

Exportar as configurações 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/85e3104d-c787-43b8-8d16-c90585a5ca6a)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/d9ae2713-1766-4674-a489-02006d3f35bd)

Install 

No final, deveremos clicar em Complete DHCP configuration 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/18c52174-08b9-4ad4-9796-a44ecb71d22e)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/f4b424f0-be16-4312-a9a1-7a04a9ee5119)
Clicamos em commit para confirmar o que está sendo oferecido 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/67a84287-ffe1-41ee-a371-409b47e55001)
Close
Close

#### Configuração 

Agora devemos configurar o novo serviço 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b8370783-2733-48a0-99e4-55525a3d88e5)

Menu Tools > DHCP

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b47c1e60-736c-42ce-a8d8-d0134c5f7372)

Aqui fazemos as configurações 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/83e08ba5-e32e-4e2a-b71f-cf790dbb5f34)

Clicamos em IPv4 com o botão direito e depois em New Scope
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/21e7edd8-3ea1-4ae8-98a6-be44aa6c8bc9)
Assim criaremos uma nova faixa. 

Abrirá o instalador, clicamos em Next 

Aqui deveremos inserir o nome, podemos adicionar o nome de preferência 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/21b6f6e4-f02c-4a1c-b262-0c78f444aed4)

Aqui definimos a faixa de rede, deve estar na mesma faixa de rede do servidor, a distribuição dos ip's começa com o último octeto 50 e vai até o 150, totalizando ip para 100 dispositivos. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2992c3b2-8e93-43e8-ad88-caf2330264be)

Next

Aqui será para definir algum ip ou faixa que não poderá ser distribuído 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/db5fed02-adda-4801-90e8-708ecdfd75e8) 

Deixaremos em branco, next 

Aqui configuraremos o tempo 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/807cd2d5-5a7e-4999-b8fb-5d5725eaac1e)

Podemos definir por quanto tempo as máquinas ficarão com aquele ip, é importante considerar a quantidade de dispositivos que podem acessar a rede MOMENTANEAMENTE para que os endereços de ip não fiquem esgotados e alguns terem acesso negado, com o tempo de ip, dispositivos com ip inativo são desconectados e o ip fica liberado para outros se conectarem. 

Colocaremos 7 dias, considerando uma empresa que não tem muitos dispositivos variados. 

Next

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5e02ccf3-ca8a-49f0-8397-6f11e68517b9)

Ele pergunta se queremos ativar as configurações agora, podemos deixar marcado Yes e prosseguir

Aqui devemos informar o gateway padrão 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/849601e8-9224-4a8e-97e3-885bdf8764b0)

Vamos adicionar 10.0.2.2
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/0b926bbd-4e88-4f68-9334-6eacd5c068a9), clicamos em Add, Next. 

Aqui devemos adicionar o DNS
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1dde4370-9d48-446d-8915-29e92d526f4f)

Adicionaremos o 1.1.1.1 e o 9.9.9.9, clicamos em Add, esperamos ele fazer a busca
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/86577f3b-80c5-4aa8-b9d4-1fc61fcdab94)
Podemos clicar em Yes 

Fica dessa forma 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a69a5a65-7e6f-4857-ae06-7efedbfff654)

Next

WINS Servers 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2ef75a67-fe51-486c-ab61-236815432cff)

Não mechemos, Next

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1593e83c-a61f-4f40-af93-91f7611364b3)

Next
Finish

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e7d15f8e-5b30-40d5-b394-fa0d6ea6505c)
Ele já adicionou o escopo 

Aqui podemos monitorar, editar ou adicionar as configurações. 

Por segurança vamos desativar 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/52bf2cad-6aff-4de5-9585-d55f416c8588)

Finalizamos o DHCP. 

### AD DC

Vamos para o último serviço de nosso servidor. 

#### Introdução 

Um diretório é uma estrutura hierárquica que armazena informações sobre os objetos na rede. Um serviço de diretório, como o AD DS (Active Directory Domain Services), fornece os métodos necessários para armazenar dados de diretório e disponibilizá-los para administradores e usuários de rede. Por exemplo, o AD DS armazena informações sobre contas de usuário, como nomes, senhas, números de telefone etc., e permite que outros usuários autorizados da mesma rede acessem essas informações.

Fonte: https://learn.microsoft.com/pt-br/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

#### Instalação

Vamos procurar pelo serviço Active Directory Domain Services
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6820ec5e-6359-4e6e-a7c3-aaff3dabb4eb)

Vamos seguir os passos de instalação costumeiros, não esqueçam de importar 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/492c1410-de51-488e-8272-aaa2f8eb045d)

Vamos salvar e instalar. 

Quando terminado, aparece um link 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/dc1240eb-e2e5-4e1b-9f91-1db88b10030a)

"promover este servidor para controlador de domínio" 

Vamos clicar nesse link.

Temos a tela de configuração de domínio 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/f4c87a98-50d2-491e-9ccd-2fc5258631b3)

Vamos criar o domínio, deixando a opção add a new forest (adicionar nova floresta) marcada.
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/7e133535-574b-4d9f-b3f3-c49cf346e0f4)

Meu domínio ficou nomeado como GABRIEL.REDES 

Next.

Aqui configuraremos a confiança e compatibilidade com outros servidores de dentro do nosso domínio
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/9448ae55-f7dd-40cb-bb8c-dac637894b7e)

Damos esse grau de conhecimento 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e45d63e6-98c4-4467-a5c1-19cc9f3c3e2a)

Devemos colocar uma senha, diferente da senha de logim do windows, **senha importante**
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6b76b193-cdd2-4155-ac0a-26192f7a393c)

Next

Estamos sem DNS, por agora vamos somente seguir
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/45bcc30f-ddcc-4362-ac62-19ee0f713ec7)

Next

Aqui é o nome que se apresenta o nosso domínio
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1261f42b-26b1-49a4-8d60-abf2c8c50d57)

Next

Diretório de log
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/40653008-7245-47b6-879d-785a3b98f1e7)

Next

Resumo
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b078931d-8f67-40db-b601-03343d5ffe63)

Next

Aqui ele verifica os pré-requisitos 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/7ab70d80-f708-4ef0-8431-5a16f357c939)

Apesar de muitas mensagens de advertência, os pré-requisitos foram verificados com sucesso e estão ok, conforme ele informa na mensagem no início da tela e nesse final. 

Podemos instalar.

Após o fim da instalação, o servidor vai reiniciar, isso é necessário para aplicar o AD DC

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/8377696b-6643-4e98-9f8d-05dd0d6be590)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/eb8826a8-8493-4718-9ceb-115e2025f074)

Podemos ver que ele já aplicou o domínio.

Nosso serviço já está disponível, observe que DNS também foi instalado junto, é importante que ele seja instalado pelo AD, no nosso caso. 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6f5f2393-7c6c-4f87-a561-9600f4dcef98)

Vamos verificar
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/bd8ba9b8-1cea-4fac-b732-e6a323c7ec20)

O serviço deve apresentar essas pastas
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2c157c11-6448-4bfa-81c3-7e4ebbf1b284)

Aqui temos upd, tcp, host, isso faz com que nosso servidor se torne um servidor web. 

#### Configurações 

Vamos adicionar um usuário, devemos ir em Active Directory Users and Computers 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/87cb4b0c-6849-4f03-85c4-302a7de30845)

Navegamos até Users
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/45bc5800-77c0-4b2d-863b-73a7694b7354)

Vamos criar uma pasta de setor para adicionar os nossos usuários lá dentro. 

Clicamos com o botão direito na pasta raiz, depois em new, Organizational Unit 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1547814f-a516-436b-b214-d7956de4ef97)

Nossa primeira pasta é a da RECEPCAO
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/34eb6306-9e81-4b2c-90b8-72b6dae92510)

Damos ok

Repetimos o processo para a segunda pasta, TI

Ficando dessa forma 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/84ab2477-0d6c-42c1-bbbd-1a1dff9716bb)

Agora dentro dessas pastas, vamos criar os usuários

Clicamos com o botão direito New -> user
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c347f1c0-2744-4866-8149-0b01faba330a)

Aqui podemos nomear nosso user
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5d1048a0-137e-4c51-8ec4-d44a05879d1d)

**Recomenda-se usar um sistema de identificação única para cada usuário**

Preenchemos com um nome representativo 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/827d1d74-6d6a-4a31-bb01-c43808ca4541)

Next

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c6c7458f-4982-499f-b8e6-26d939931f91)

Vamos dar um senha, **lembrando que o usuário deve saber dessa senha**. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/101cc6bb-9ad1-4ab3-a98b-bf2bbf348e69)

Observe também a caixa de seleção marcada, indicando que o usuário poderá escolher uma outra senha no próximo login, é importante que os usuários decidam permanecer ou trocar de senha. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/edf2d1b4-3deb-45a0-83a3-e30d5f8efd35)

Aqui um resumo. 

Finish 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/993791c1-e928-42ca-bd7d-3b8589fca245)


Agora repetiremos o mesmo processo com o departamento de ti. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6023363f-4538-46e6-bb72-73d51d8944bd)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/cb4662d1-b116-4c66-a795-0f04178ab4c1)

Aqui marcaremos uma caixa diferente, o setor de ti tem mais liberdade, eles podem estar presentes e escolher a senha direto. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/0728e91e-aa71-4c3a-8108-16b93559c848)

Vamos agora configurar a conexão com as máquinas. 

Devemos ir configurações de política de grupo 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/43b787ab-9623-4d9e-a29d-48fda58482ad)

Devemos navegar até as nossas pastas
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/caaf713b-bee6-4195-b2ba-4fa4804f3e80)

clicamos com o botão direito e Create a GPO
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/17db5539-6216-4fbf-9e44-43539f1437b4)

Damos o nome de recepcao regras
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/e2bd4045-35b3-4737-b5a7-d3a4229d971b)

Vamos clicar com o botão direito e edit
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c5ed95b9-f748-40de-829c-69cb51708e78)

Aqui podemos ver e configurar todas as regras do sistema desse usuário. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/d8dfb53d-5985-4a4e-940c-f7c3cdd79719)

Devemos navegar pelas pastas para encontrar as regras específicas de cada parte, as regras podem limitar ou permitir ações do usuário nas máquinas, essa regra, por exemplo, se trata do usuário adicionar ou remover aplicativos, clicamos nela 2x

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/f2736e2e-6f40-4ffc-b670-72af1b80e148)
Temos uma explicação da regra, lá em cima podemos deixar não configurada, ativada ou desativada 

Irei apertar selecionar disable, depois apply e então ok. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/0cc4676c-6b16-47ae-b065-da056cbbfe69)

Cada configuração depende do grupo de usuários destinados. 

Uma configuração interessante de se colocar, são as auditorias 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/b6c43ba7-894b-430c-b72f-8b84f3ba35cc)

Elas fazem um histórico das ações realizadas. 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/ba327130-f4c0-42cc-98de-54694b3058cf)
Para ativá-las, damos dois cliques e marcamos conforme a imagem, depois apertar em apply e dar ok 

Repetir para todas 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/ebcf90c1-f57b-4d81-aaaa-71e11b105a6f)

Vamos adicionar também dois logins interativo 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a8dbdb0e-1643-4ca5-b961-37ab60a7938b)

Este permitirá criar um título visto no login 
Mesmo procedimento 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/5d8719eb-acd6-49f7-99fd-7ee1bf65038c)

O outro é este 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/6edbadc1-31ff-4be9-9d1e-2d4b72cf9883)

Ele permite adicionar uma mensagem no início 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/a1249b86-c8f0-452e-96b9-832aad14f2a9)

Pode ser configurado para dar instruções importantes sobre o servidor ou a empresa. 

Vamos configurar regras para as senhas 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/186ce6a5-b33e-4046-b543-5fb421b18fba)

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/29359b3c-d196-4f48-9c0b-f20a88329020)
Quantas senhas manter no histórico 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1d980c76-ed82-4149-87a6-131ed0359b69)
Idade máxima das senhas, em dias

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/696584b0-d36a-4027-8813-05dc2ae4acd4)
Idade mínima

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/3de4579f-6cfa-402a-9a88-4f446ce42500)
Quantidade de caracteres 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/2af1e6aa-6ec6-4cae-be55-9c02de0eaebc)
Exigir complexidade 

Configuramos dessa forma
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/1664a8dc-e5b1-4dc3-ab3e-54078fc5b27b)

Podemos seguir esse mesmo modelo para outros setores, tudo depende da finalidade do servidor. 

## Conclusão 

O trabalho para a disciplina de rede II se deu pela configuração de um servidor windows, foram configurados os serviços de IIS e FTP, Compartilhamento de Arquivos e Impressoras, DHCP e Active Directory (AD DC) & Acesso do Cliente. 
Os exemplos feitos visam o aprendizado, foram feitos seguindo instruções em ambiente de sala de aula, algumas práticas podem variar em ambiente de produção, dependendo do modo de trabalho de cada empresa ou do objetivo de criação de cada servidor, mas até aqui foi fornecido uma base para a criação de um servidor eficiente e que cumpre o objetivo. 



