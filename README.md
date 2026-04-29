# GLPI - Guia de Instalação em Ambiente Linux

Este documento apresenta um guia padronizado para instalação do GLPI em ambientes Linux, independente da distribuição utilizada.

O objetivo é fornecer uma base confiável para implantação do :contentReference[oaicite:0]{index=0} em ambientes de teste, homologação ou produção.

---

# 1. Pré-requisitos do Ambiente

Antes da instalação, o servidor deve atender aos seguintes requisitos:

## Sistema Operacional
- Distribuição Linux baseada em Debian ou RedHat
- Acesso root ou permissões sudo

## Componentes necessários
- Servidor Web: Apache ou Nginx
- Banco de Dados: MySQL ou MariaDB
- PHP versão 8.1 ou superior

## Extensões PHP obrigatórias
- php-mysql  
- php-curl  
- php-gd  
- php-xml  
- php-mbstring  
- php-zip  
- php-intl  
- php-bz2  
- php-imap  
- php-apcu  

---

# 2. Atualização do Sistema

sudo apt update && sudo apt upgrade -y

---

# 3. Instalação do Servidor Web (Apache)

sudo apt install apache2 -y

---

# 4. Instalação do Banco de Dados

sudo apt install mariadb-server -y

---

# 5. Instalação do PHP e Dependências

sudo apt install php php-mysql php-curl php-gd php-xml php-mbstring php-zip php-intl php-bz2 php-imap php-apcu -y

---

# 6. Inicialização dos Serviços

sudo systemctl enable apache2  
sudo systemctl start apache2  

sudo systemctl enable mariadb  
sudo systemctl start mariadb  

---

# 7. Criação do Banco de Dados

sudo mysql -u root -p

CREATE DATABASE glpi;  
CREATE USER 'glpi_user'@'localhost' IDENTIFIED BY 'senha_forte';  
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi_user'@'localhost';  
FLUSH PRIVILEGES;  
EXIT;

---

# 8. Download da Aplicação

wget https://github.com/glpi-project/glpi/releases/latest/download/glpi.tgz

---

# 9. Extração dos Arquivos

tar -xvzf glpi.tgz

---

# 10. Implantação no Servidor Web

sudo mv glpi /var/www/html/

---

# 11. Ajuste de Permissões

sudo chown -R www-data:www-data /var/www/html/glpi  
sudo chmod -R 755 /var/www/html/glpi  

---

# 12. Reinicialização do Servidor Web

sudo systemctl restart apache2

---

# 13. Acesso à Aplicação

A instalação pode ser acessada através do navegador:

http://IP_DO_SERVIDOR/glpi

---

# 14. Finalização da Instalação

Após concluir o assistente de instalação no navegador, execute a remoção do instalador:

sudo rm -rf /var/www/html/glpi/install/install.php

---

# 15. Validação

A instalação será considerada concluída com sucesso se:

- A interface web estiver acessível  
- O login administrativo estiver funcionando  
- O banco de dados estiver conectado corretamente  

---

# 16. Conclusão

A aplicação foi implantada com sucesso e encontra-se operacional para uso em ambiente Linux.

Este guia pode ser reutilizado como padrão de instalação em diferentes distribuições.
