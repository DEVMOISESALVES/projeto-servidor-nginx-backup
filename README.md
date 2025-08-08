# projeto-servidor-nginx-backup
Projeto: Servidor Web Nginx em Docker com Backup Automatizado
Projeto: Servidor Web Nginx em Docker com Backup Automatizado
Criação de uma imagem Docker personalizada para um servidor Nginx e desenvolvimento de um script de backup em Bash para garantir a segurança dos dados persistentes do site.

🎯 Objetivo do Projeto
Este projeto teve como objetivo demonstrar competências essenciais em conteinerização e automação. O desafio consistiu em duas partes principais:

Criar um ambiente de servidor web consistente e reproduzível utilizando uma imagem Docker personalizada com Nginx.

Desenvolver uma solução de automação robusta para realizar backups dos dados persistentes da aplicação, simulando uma tarefa crítica de administração de sistemas.

✨ Competências Demonstradas
Criação de Imagens Docker (Dockerfile): Construção de uma imagem customizada a partir de uma base Linux, incluindo a instalação de serviços.

Automação de Tarefas com Shell Script (Bash): Desenvolvimento de um script para automatizar uma tarefa complexa, incluindo o uso de variáveis, comandos do sistema e lógica condicional.

Gestão de Dados Persistentes (Docker Volumes): Utilização de volumes nomeados para garantir que os dados da aplicação sejam desacoplados do ciclo de vida do contêiner.

Administração de Permissões Linux: Compreensão e aplicação de permissões de ficheiros (chmod) e escalonamento de privilégios (sudo) para interagir com recursos do sistema.

Resolução de Problemas (Debugging): Diagnóstico e correção de erros relacionados a caminhos de ficheiro e permissões de acesso entre o sistema host e os volumes do Docker.

🛠️ Tecnologias Utilizadas
Docker: Para a criação da imagem e execução do contêiner.

Nginx: Como serviço de servidor web.

Bash (Shell Script): Para a lógica de automação do backup.

Tar: Para a compactação e arquivamento dos dados.

⚙️ Detalhes da Solução
A solução foi implementada em duas frentes:

1. O Servidor Web Conteinerizado
Foi criado um Dockerfile para gerar uma imagem padronizada que serve uma página web estática com o Nginx. Para garantir que os dados do site (ficheiros HTML) não fossem perdidos ao recriar o contêiner, foi utilizado um volume nomeado (meu-site-data), montado no diretório padrão do Nginx (/usr/share/nginx/html).

2. O Script de Backup Automatizado (backup.sh)
Foi desenvolvido um script em Bash que realiza as seguintes operações de forma inteligente:

Nomenclatura Dinâmica: Gera um nome de ficheiro único para cada backup, incluindo a data e hora exatas da sua criação (ex: backup_site_2025-08-07_23-05-10.tar.gz), para evitar a sobreposição de arquivos e facilitar a organização.

Compactação Eficiente: Usa o comando tar com a flag gzip para criar um arquivo .tar.gz comprimido do diretório do volume, economizando espaço em disco.

Verificação de Sucesso: Implementa uma lógica condicional (if [ $? -eq 0 ]) para verificar se o comando tar foi executado com sucesso e reportar o status final da operação (sucesso ou erro) para o utilizador.

Criação Segura de Diretórios: Utiliza mkdir -p para garantir que a pasta de destino dos backups exista, evitando erros caso o script seja executado pela primeira vez.

💡 Principal Desafio e Aprendizado
O principal desafio técnico do projeto foi aceder aos dados do volume Docker, que residem no diretório /var/lib/docker/volumes/ no sistema host. Como este diretório é propriedade do utilizador root, foi necessário executar o script de backup com privilégios de administrador (sudo). Esta experiência reforçou a compreensão da interação de segurança e permissões entre o host e o ecossistema Docker.

🚀 Como Replicar o Ambiente
Construir a imagem Docker:

Bash

docker build -t meu-servidor-web:v1 .
Criar o volume e iniciar o contêiner:

Bash

docker volume create meu-site-data
docker run -d -p 8080:80 -v meu-site-data:/usr/share/nginx/html meu-servidor-web:v1
Executar o script de backup:

Bash

sudo ./backup.sh
