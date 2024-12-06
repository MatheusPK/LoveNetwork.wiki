# LoveNetwork
## Breve Descrição

LoveNetwork é uma biblioteca desenvolvida para simplificar a criação de sistemas de comunicação em rede em Lua, especialmente no framework LÖVE 2D. Projetada para jogos que demandam comunicação em tempo real, como multiplayer, a biblioteca utiliza sockets UDP para oferecer baixa latência e alta performance.

Com ferramentas intuitivas, a LoveNetwork permite criar servidores e clientes de forma rápida e prática, gerenciando automaticamente conexões, transmissão de dados e serialização de objetos.

A biblioteca é destinada a desenvolvedores de jogos que possuam conhecimento básico em redes, incluindo arquitetura de redes e protocolos de comunicação, além de familiaridade com o LÖVE 2D. Como lidar com redes pode ser desafiador, a LoveNetwork atua como um facilitador, reduzindo a complexidade sem comprometer a flexibilidade.

Nota: A LoveNetwork é uma solução específica para o LÖVE 2D e só funciona dentro desse contexto.

## Visão de Projeto
### Cenário Positivo 1: Conexão bem-sucedida entre cliente e servidor
João, um desenvolvedor iniciante em redes, está criando um jogo multiplayer simples em Love2D. Ele decide usar o LoveNetwork para gerenciar as conexões. Primeiro, João configura um servidor que aceita conexões na porta 12345 e define um callback para imprimir mensagens recebidas. Em seguida, cria um cliente que se conecta ao servidor e envia a mensagem: "Olá, servidor!".

Ao executar o jogo, João vê no console do servidor:
```Olá, servidor!```

Satisfeito com o resultado, João adiciona a funcionalidade de enviar mensagens do servidor de volta ao cliente, consolidando a comunicação bidirecional.

### Cenário Positivo 2: Uso de schemes para comunicação estruturada
Ana está desenvolvendo um jogo de estratégia em tempo real e precisa transmitir coordenadas e nomes de unidades entre clientes e o servidor. Ela descobre que o LoveNetwork tem suporte para schemes e decide utilizá-los para estruturar os dados.

Ana cria um scheme com campos x, y, e unit_name no cliente e o utiliza para serializar os dados { x = 15, y = 30, unit_name = "Cavaleiro" }. O servidor recebe os dados serializados, desserializa-os e os exibe no console:
```
Unidade recebida:
x = 15  
y = 30  
unit_name = Cavaleiro
```
Com isso, Ana garante que a comunicação seja segura e padronizada, mesmo em cenários complexos.

### Cenário Negativo 1: Falha na conexão devido a uma porta errada
Lucas, um estudante de jogos, está tentando conectar seu cliente ao servidor. Ele inicializa o servidor na porta 12345, mas acidentalmente configura o cliente para se conectar à porta 54321. Ao executar o jogo, o cliente não consegue estabelecer a conexão e exibe um erro:

```Erro: Não foi possível conectar ao servidor na porta 54321```

Lucas percebe o engano ao revisar o código e corrige a porta no cliente. Após o ajuste, a conexão é estabelecida corretamente, e o jogo funciona como esperado.

### Cenário Negativo 2: Dados inconsistentes com o scheme
Clara está desenvolvendo um jogo de plataforma multiplayer. Para enviar informações sobre os personagens, ela define um scheme com campos x, y, e name. No entanto, ao testar o jogo, o cliente envia dados que não seguem o esquema: { x = "esquerda", y = 10, name = 123 }.

No servidor, o callback para processar a mensagem falha ao tentar desserializar os dados, resultando em um erro:

```Erro: Os tipos dos campos não correspondem ao esquema definido```

Clara corrige o problema implementando uma validação dos dados no cliente antes de enviá-los e adicionando um tratamento de erros no servidor para ignorar mensagens inválidas, evitando que o jogo pare de funcionar.

## Documentação Técnica do Projeto
### Especificação de requisitos funcionais e não-funcionais do sotware
Requisitos Funcionais

	1. Permitir a criação de servidores em rede para jogos desenvolvidos no framework LÖVE 2D.
	2. Facilitar o gerenciamento de conexões entre clientes e servidores.
	3. Implementar comunicação bidirecional utilizando sockets UDP.
	4. Oferecer suporte à serialização e desserialização de objetos para troca de dados.
	5. Simplificar a implementação de lógica de rede com uma API intuitiva e modular.

Requisitos Não-Funcionais

	1. Garantir baixa latência nas operações de comunicação.
	2. Manter alta performance mesmo com múltiplos clientes conectados.
	3. Ser compatível exclusivamente com o framework LÖVE 2D.
	4. Documentação detalhada para desenvolvedores com exemplos práticos.
	5. Código organizado e modular para fácil manutenção e extensibilidade.

### Descrição ou Modelo de Arquitetura, Dados e Semântica

Arquitetura

	• Client: Lida com as conexões ao servidor, gerenciamento de eventos de rede e envio de dados.
	• Server: Responsável por aceitar conexões, monitorar os clientes conectados e processar os dados recebidos.

Abaixo está a modelagem de cada ums dos componentes, incluindo métodos/propriedades publicas e privadas, onde os métodos públicos serão descritos em outra seção

<img width="256" alt="Captura de Tela 2024-12-06 às 20 53 22" src="https://github.com/user-attachments/assets/62aafa48-fbb6-4509-a03b-a35c0a9349da">
<img width="258" alt="Captura de Tela 2024-12-06 às 20 53 40" src="https://github.com/user-attachments/assets/421506c9-442f-4ac6-8d7b-48c5b9e53c84">

Dados e Semântica

	• Comunicação é feita via sockets UDP, otimizando a troca de dados com baixa sobrecarga.
	• Os dados enviados entre clientes e servidores são serializados em objetos estruturados, garantindo interoperabilidade e integridade.
	• Eventos como “conexão estabelecida” ou “dados recebidos” são representados por callbacks personalizados.
## Manual de Utilização para Usuários Contemplados

```
{ 
  Guia de Instruções:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para criar um servidor faça:
  Passo 1: importe a biblioteca
  `local loveNetwork = require('LoveNetwork')`

  Passo 2: inicialize o objeto do servidor passando os parâmetros (ip, porta, taxaDeAtualizaçãoServidorPorSegundo)
  `local server = loveNetwork:newServer('192.168.0.1', '12345', 10)`
 
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para criar um cliente faça:
  Passo 1: importe a biblioteca
  `local loveNetwork = require('LoveNetwork')`

  Passo 2: inicialize o objeto do servidor passando os parâmetros (ipServidor, porta, identificadorClient)
  `local client = loveNetwork:newClient('192.168.0.1', '12345', 'meuIdCliente')`
 
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para criar um scheme faça:
  Passo 1: Criar uma tabela no seguinte formato
    `
     SCHEME = {
      {key = "nomeDoCampo", type = "tipoDoCampo", scheme = "opcional", size = "opcional"},
      {…},
      {…}
     }
    `

   Cada elemento dentro do "scheme" representa um campo específico e suas características associadas. A propriedade "key" indica o nome do 
   campo, "type" define o tipo de dado que o campo deve conter (como integer, float, string ou table), "scheme" é opcional e pode ser usado 
   para campos do tipo "table", especificando um esquema adicional para interpretar o conteúdo dessa tabela, e "size" é opcional e usado para 
   limitar o tamanho de campos do tipo 'string'. Em resumo, esse 'scheme' fornece uma estrutura flexível para a interpretação consistente de 
   dados em uma tabela, independentemente do tipo ou formato específico desses dados.

   Exemplo de schemes:
   `
    INPUT_KEY = {
     {key = "key", type = "string", size = 5}
    }

    INPUT = {
     {key = "keys", type = "table", scheme = "INPUT_KEY"},
     {key = "dt", type = "float"},
     {key = "rotation", type = "float"}
    }
   ` 

  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para fazer o setup do cliente:
  Passo 1: importe a biblioteca

  Passo 2: inicialize o objeto do cliente

  Passo 3: Registre um scheme para o evento 'w', voce deve deixar esse scheme no mesmo formato do registrado no servidor.
  `client:registerScheme('w', schemeWorldState)`

  Passo 4: Defina uma função de callback para o evento 'w', essa função que ira ser chamada quando o servidor enviar uma mensagem.
  `client:registerScheme('w', schemeWorldState)`

  Passo 5: Conecte-se ao servidor
  `client:connect()`

  Passo 6: Registre scheme para enviar mensagens personalizadas para o servidor, lembrando que o scheme deve ser igual ao do servidor

  Passo 7:
  `function love.update(dt)
    client:update(dt)
   end`
  
  Um detalhe importante é que para o servidor interpretar a sua mensagem, ela deve estar devidamente registrada como um scheme nos dois lados, cliente e servidor.

  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para receber uma mensagem no cliente faça:
  Passo 1: Setup do cliente

  Passo 2: Crie um scheme

  Passo 3: Registre o scheme no cliente com os parâmetros (nomeEvento, tabelaSchemeCriada)
  `client:registerScheme('movimentacao', schemeMovimentacao)`

  Passo 4: Defina um callback para essa mensagem no servidor, pkg é uma tabela com o conteúdo da mensagem
  `client:onReceive('movimentacao', function(pkg)
     print(pkg.content)
   end`

  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para fazer o setup do servidor:
  Passo 1: Importe a biblioteca

  Passo 2: Inicialize o objeto do servidor 

  Passo 3: Registre um scheme vazio para o evento 'c', ele é utilizado para salvar as referencias dos clientes conectados
  `server:registerScheme('c', {})`

  Passo 4: Registre um scheme para o evento 'w', voce pode deixar esse scheme em qualquer formato, ele serve para mapear o estado do mundo do seu jogo e ele é enviado para todos os clientes conectados no servidor.
  `server:registerScheme('w', schemeWorldState)`

  Passo 5: Implemente a função `renderWorldState`, essa função deve retornar uma tabela no formato da scheme do evento 'w'
    `server.renderWorldState = function()
         return {playerCount = 10, zombiesAlive = 20}
    end`

  Passo 6: Com isso feito, a biblioteca irá enviar periodicamente o estado do mundo para os clientes conectados.

  Passo 7: Registre outros schemes para receber diferentes tipos de mensagens, lembrando que o scheme deve ser igual ao do cliente

  Passo 8: Ative o servidor
  `function love.update(dt)
    server:update(dt)
   end`

  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Para receber uma mensagem no servidor faça:
  Passo 1: Setup do servidor

  Passo 2: crie um scheme

  Passo 3: registre o scheme no servidor com os parâmetros (nomeEvento, tabelaSchemeCriada)
  `server:registerScheme('movimentacao', schemeMovimentacao)`

  Passo 4: defina um callback para essa mensagem no servidor
  `server:onReceive('movimentacao', function(data, client)
     print(data)
   end`
}


```    
