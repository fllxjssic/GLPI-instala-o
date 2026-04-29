GLPI - Guia de Instalação (Genérico Linux)

Este guia descreve a instalação do GLPI em sistemas Linux, independente da distribuição.

1. Pré-requisitos

Certifique-se de que o ambiente possui:

Servidor Web: Apache ou Nginx
PHP 8.1 ou superior
Banco de dados: MySQL ou MariaDB
Acesso root ou sudo
2. Instalação de dependências

Instale os seguintes componentes usando o gerenciador de pacotes da sua distribuição:

Apache ou Nginx
MySQL ou MariaDB
PHP e extensões obrigatórias:
php-mysql
php-curl
php-gd
php-xml
php-mbstring
php-zip
php-intl
php-bz2
php-imap
php-apcu

Exemplo:

# Debian/Ubuntu
apt install apache2 mariadb-server php php-mysql php-curl php-gd php-xml php-mbstring php-zip php-intl php-bz2 php-imap php-apcu

# RHEL/CentOS/AlmaLinux
yum install httpd mariadb-server php php-mysqlnd php-curl php-gd php-xml php-mbstring php-zip php-intl php-bz2 php-imap php-pecl-apcu
3. Configuração do banco de dados

Acesse o banco:

mysql -u root -p

Execute:

CREATE DATABASE glpi;
CREATE USER 'glpi_user'@'localhost' IDENTIFIED BY 'senha';
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi_user'@'localhost';
FLUSH PRIVILEGES;
4. Download do GLPI

Baixe a versão mais recente:

wget https://github.com/glpi-project/glpi/releases/latest/download/glpi.tgz
5. Extração
tar -xvzf glpi.tgz
6. Deploy da aplicação

Mova para o diretório do servidor web:

mv glpi /var/www/html/

(ou /var/www/, /srv/http/, dependendo da distro)

7. Permissões
chown -R www-data:www-data /var/www/html/glpi
chmod -R 755 /var/www/html/glpi

(usuário pode variar: apache, nginx, etc.)

8. Configuração do servidor web

Garanta que o serviço esteja ativo:

systemctl enable apache2
systemctl start apache2

ou

systemctl enable httpd
systemctl start httpd
9. Acesso via navegador

Acesse:

http://IP_DO_SERVIDOR/glpi
10. Assistente de instalação

Na interface web:

Escolha o idioma
Aceite os termos
Configure o banco de dados
Crie o usuário administrador
11. Pós-instalação

Remova o instalador:

rm -rf /var/www/html/glpi/install/install.php

12. Validação da implantação

Após concluir todos os passos anteriores, valide se a aplicação está acessível via navegador:

http://IP_DO_SERVIDOR/glpi

Se a interface do GLPI for exibida corretamente e o login puder ser realizado, a instalação foi concluída com sucesso.

13. Status da aplicação

A aplicação encontra-se em execução no servidor, com os seguintes serviços ativos:

Servidor web (Apache ou Nginx) em funcionamento
Banco de dados operacional
Interface web acessível
14. Conclusão

A aplicação foi implantada com sucesso e está pronta para uso em ambiente web.

15. Próximos passos

Após a implantação, recomenda-se realizar as seguintes configurações:

Alterar credenciais padrão de acesso
Configurar rotinas de backup do banco de dados
Implementar HTTPS para acesso seguro
Definir monitoramento do ambiente
