# WINDOWS SERVER 
## Máquina virtual  
### Criando a máquina virtual 
### Conhecendo o ambiente 
## Configurando os serviços 

### IIS 

![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/c4d060e8-fc8c-4459-9974-d27012caa1e2)
No final da instalação clicaremos em close 
 
![image](https://github.com/Gabriel-SSantos/Windows_Server/assets/97918580/450142ce-e3b1-45e3-9c99-6a3d65e7aa16)

o serviço já fica disponível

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
Esse configuração depende do ambiente de trabalho, no nosso caso podemos deixar a opção padrão. 
