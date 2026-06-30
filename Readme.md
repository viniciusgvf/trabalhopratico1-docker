# Primeiro Trabalho Prático DOCKER

### Executando o projeto
Para executar este projeto é preciso que exista uma pasta "git", no mesmo nível que os arquivos relativos ao Docker (chamarei de raiz_projeto apartir de agora), onde será executado o git clone do projeto (ou seja, será feito o download do codigo em https://github.com/fams/guess_game). Verifique se pasta root vai estar com o nome "/git/guess_game/". Faça um rename se necessário.
Na pasta raiz_projeto, executar o comando "docker compose up --build -d --scale backend=X", sendo X o numero de instancias de backend criadas.

Para iniciar o jogo, basta abrir o navegador e entrar no localhost (http://localhost)

## Docker-compose

Primeiramente é criado o arquivo docker-compose, que estruturará todos os containers criados neste trabalho.

Senti a necessidade de estar alinhado a proposta DRY, portanto (após pesquisa do Google), estarei utilizando extension fields para configurações que são utilizadas em multiplos lugares como login e senha. Lembrando que estou coloando login e senha em um dockerfile, poiis estamos num ambiente academico, e controlado (de testes). Na prática seria melhor colocar num key-vault ou outra solução. 


## NGINX configuration file
Esta seção explicará decisões de configuração do nginx necessários para este trabalho.

## Dockerfiles

Esta seção conterá todos os arquivos dockerfiles necessários para o funcionamento deste trabalho. Todos os serviços (criados por dockerfile ou não) estão com a diretiva de always reestart. Assim caso algum falhe, imediatamente tentará se reeguer.

### Frontend
Esta seção trata dos serviços de front que serão levantados neste trabalho. No Dockerfile.front foi decidido fazer o build em multi stagging. Deta forma, primeiro iniciamos uma imagem com o node:18 e realizamos o build da aplicação. Somente depois iniciamos o nginx para servirmos a aplicação web.

### Backend
Esta seção trata dos serviços de backend que serão levantados neste trabalho. Como serão necessário multiplos containers de backend, por esta razão a arquitetura deve subir com o comando "docker compose up --scale backend=X", onde X é o numero de containers de backend a subirem.

A prinicipio tentei iniciar o container de backend pelo "start-backend.sh", mas depois percebi que como eu precisava que ele fosse iniciado com uma variavel de ambiente diferente deste arquivo, tive que iniciar pelo "run.py" (no dockerfile.back) injetando as variaveis de ambiente necessarias no compose.

Os containers de back end, tem a propriedade de "depends_on" para que sejam "levantadas" apenas depois de que database subir, para evitar tentativas de conexão mal sucedidas. Além disso, é executado o pip install requirements para baixar as bibliotecas necessárias.

### Bando de dados
Esta seção trata sobre o container do Postgres. Nã foi exposto nenhuma porta explicitamente para ter melhor segurança. Foi criado um service-health-check para que o backend esteja funcionando somente quando o banco estiver. Além disso utilizando-se de um volumes, estamos com os dados do jogo persistidos, mesmo quando 1 ou todos os serviços falharem