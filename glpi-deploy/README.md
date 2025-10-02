# 📦 Ansible – Deploy Automático do GLPI

Este repositório contém um conjunto de **roles Ansible** para realizar o deploy completo e seguro do [GLPI](https://glpi-project.org/) em ambiente Linux (Ubuntu 22.04 LTS recomendado).

---

## 🔎 Funcionalidades

- Instalação e configuração do **MariaDB** com boas práticas (UTF8MB4, InnoDB, conexões otimizadas).
- Instalação do **PHP 8.1+** com extensões necessárias e ajustes de performance.
- Configuração do **Apache2** com VirtualHost, hardening de segurança e logs dedicados.
- Instalação do **GLPI** a partir do GitHub (última versão definida em variável).
- Configuração de **cron jobs** para execução automática de tarefas do GLPI.
- Configuração de **SSL Let’s Encrypt** com renovação automática.
- Rotina de **backups automáticos** (banco + arquivos).

---

## 📂 Estrutura

```bash
ansible-glpi/
├── inventories/
│ └── production
├── playbook.yml
└── roles/
    ├── dependencias/
    ├── database/
    ├── php/
    ├── apache/
    ├── glpi/
    ├── ssl/
    └── backup/
```

### Roles

- ⚙️ dependencias: prepara o servidor com pacotes básicos.

- 🗄️ database: instala e configura o MariaDB para armazenar os dados.

- 🐘 php: adiciona o PHP e as extensões necessárias.

- 🌐 apache: sobe o Apache2 com as configs do GLPI.

- 📦 glpi: faz a instalação ou atualização do GLPI na versão desejada.

- 🔒 ssl: aplica certificados SSL automaticamente via certbot.

- 💾 backup: agenda backups diários do banco e dos arquivos enviados por usuários.

## ⚙️ Pré-requisitos

- Servidor Linux (Ubuntu 22.04 LTS recomendado).
- Usuário com acesso SSH e permissões `sudo`.
- Python e Ansible instalados na máquina de controle.

## 🖥️ Inventário

Edite o arquivo `inventories/production`:

```ini
[glpi_servers]
meu-servidor-glpi ansible_host=192.168.10.50 ansible_user=ubuntu
```

## 🔧 Variáveis

As principais variáveis estão em playbook.yml e podem ser customizadas:

```yaml
glpi_version: "10.0.14"
glpi_db_name: "glpi"
glpi_db_user: "glpiuser"
glpi_domain: "glpi.seudominio.com"

php_memory_limit: "512M"
php_max_execution_time: "300"
php_upload_max_filesize: "32M"
php_post_max_size: "32M"
```

As seguinte variáveis recomendo que sejam guardadas em um vault Ansible, ou em variáveis de ambiente:

### Vault

```bash
# Criar Vault
ansible-vault create group_vars/all/vault.yml

# Editar variáveis
ansible-vault edit group_vars/all/vault.yml
```

### Variáveis sensíveis

```yaml
mariadb_root_password: "senha_forte"
glpi_db_password: "senha_forte"
glpi_admin_email: "admin@gseudominio.com"
cloudflare_api_token: "api_toke"
ansible_become_password: "senha_root"
```

> ⚠️ **Atenção**: Altere **glpi_db_password** e **glpi_domain** antes da execução.

## ▶️ Execução

Para executar o playbook em produção com um arquivo que contém a senha do vault:

```bash
ansible-playbook -i inventories/production playbook.yml  --vault-password-file vault-password.txt
```

Ou se quiser que ela seja pedida a cada execução:

```bash
ansible-playbook -i inventories/production playbook.yml  --ask-vault-pass
```

## 🔐 Pós-instalação

- Acesse a interface em: `https://glpi.seudominio.com`

- Usuário padrão: **glpi/glpi** (alterar imediatamente).

## 📦 Backups

- O playbook cria um script em `/usr/local/bin/glpi_backup.sh` e agenda execução diária.

- Backups são salvos em `/backup` e incluem:

  - Dump do banco MySQL.

  - Arquivos do diretório `glpi/files/`.

## 🛠️ Manutenção

- Renovação de SSL é feita automaticamente via certbot.timer.

- Logs do GLPI: /var/log/apache2/glpi_error.log e /var/log/apache2/glpi_access.log.

- Cron do GLPI: /etc/cron.d/glpi.

## 📜 Licença

Este playbook é distribuído sob licença **GPLv3**.
