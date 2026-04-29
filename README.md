# Instalação do GLPI

Este documento descreve o passo a passo para instalação do GLPI em ambiente Linux utilizando Apache, MariaDB e PHP.

---

## 🧰 Pré-requisitos

Execute todos os comandos como `root` ou com `sudo`.

Atualize o sistema:

```bash
sudo apt update && sudo apt upgrade -y
```

Instale pacotes básicos:

```bash
sudo apt install wget curl unzip gnupg2 -y
```

---

## 🌐 Instalação do Apache

```bash
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl start apache2
```

---

## 🐬 Instalação do MariaDB

```bash
sudo apt install mariadb-server -y
sudo systemctl enable mariadb
sudo systemctl start mariadb
```

---

## 🧱 Instalação do PHP e extensões

```bash
sudo apt install php php-mysql php-curl php-gd php-xml php-mbstring php-zip php-intl php-bz2 php-imap php-apcu -y
```

---

## 🗄️ Criação do banco de dados

Acesse o MariaDB:

```bash
sudo mysql -u root
```

Execute:

```sql
CREATE DATABASE glpi CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE USER 'glpi_user'@'localhost' IDENTIFIED BY 'SENHA_FORTE';
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## 📥 Download do GLPI

```bash
wget https://github.com/glpi-project/glpi/releases/latest/download/glpi.tgz
```

---

## 📦 Extração

```bash
tar -xvzf glpi.tgz
```

---

## 📁 Deploy da aplicação

```bash
sudo mv glpi /var/www/html/
```

---

## 🔐 Permissões

```bash
sudo chown -R www-data:www-data /var/www/html/glpi
sudo chmod -R 755 /var/www/html/glpi
```

---

## ⚙️ Configuração do Apache

Reinicie o serviço:

```bash
sudo systemctl restart apache2
```

---

## 🌐 Acesso ao sistema

Abra no navegador:

```
http://SEU-IP/glpi
```

Exemplo:

```
http://192.168.0.100/glpi
```

---

## 🧭 Assistente de instalação

No navegador:

- Selecionar idioma  
- Aceitar termos de uso  
- Informar banco de dados  
- Criar usuário administrador  

---

## 🔒 Pós-instalação (segurança)

Remover instalador:

```bash
sudo rm -rf /var/www/html/glpi/install/install.php
```

---

## 🧪 Validação da instalação

A instalação será considerada concluída quando:

- Interface web estiver acessível  
- Login administrativo funcionar  
- Conexão com banco estiver OK  

---

## ✅ Conclusão

O GLPI foi instalado com sucesso e está operacional para uso em ambiente de monitoramento e gestão de ativos.

---

## 🚀 Próximos passos recomendados

- Configurar HTTPS (SSL)  
- Ajustar backups automáticos do banco  
- Configurar envio de e-mails  
- Implementar monitoramento do servidor

---

## 🚀 Portfólio

Este projeto faz parte de um laboratório de infraestrutura contendo:

- GLPI (ITSM / chamados)
- Zabbix (monitoramento)
- Wazuh (segurança / SIEM)
  
