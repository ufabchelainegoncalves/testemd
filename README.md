
# Playbook Ansible para Configuração do Coderunner

Este playbook Ansible foi configurado para uso em uma máquina com Linux **Ubuntu 24**. Ele pode ser adaptado conforme as necessidades específicas do ambiente e deve respeitar o ecossistema de hardware e software disponível.

---

## Configuração do Servidor

O servidor foi preparado para funcionar com o plugin **Coderunner** no **Moodle**, utilizando o servidor **Jobe** para executar códigos de questões de programação. A comunicação com o Moodle é feita via **HTTP** e **API REST**, e as questões são armazenadas no banco de questões do Moodle.

---

## Permissões de Acesso

O firewall permite comunicação HTTP apenas a partir da máquina Moodle e de redes autorizadas. O acesso por **SSH** deve ser restrito a IPs permitidos (por exemplo, de VLANs específicas).

---

## Estrutura de Roles

### `securing`

Contém tarefas agrupadas nos arquivos `apparmor.yml` e `ufw.yml`. Os perfis **AppArmor** são criados com templates **Jinja**, com um modelo geral e outro específico para arquivos SQLite (`.db`). Após a instalação, os perfis podem ser aplicados em modo **enforce** usando um playbook separado (`modos_aa.yml`), localizado na pasta `accessories`, juntamente com o script `logs.py`, que coleta logs do AppArmor, firewall e Apache.

### `namehost`

Atualiza pacotes do sistema, configura o nome da máquina e ajusta o fuso horário. O idioma permanece o da instalação.

### `preinstall`

Instala os pacotes necessários para a operação e manutenção da máquina, além dos requisitos para o Coderunner.

### `jobe`

Realiza o download e a instalação da aplicação **Jobe** na pasta HTML.

### `postinstall`

Realiza verificações do estado da instalação.

### `zabbix`

Instala o cliente **Zabbix**. A configuração do firewall foi movida para a role `securing`.

---

## Diretório `accessories`

Esta pasta contém arquivos que podem ser usados para configurar o servidor **Jobe**.

- O playbook `libs.yml` instala módulos para **Python3** que não são instalados por padrão, mas são comuns em programação, incluindo módulos para machine learning, gráficos e estatística.
- O playbook `modos_aa.yml` configura os perfis AppArmor para trabalharem em modo **enforce** ou **complain**, atualizando a lista de perfis para o modo de trabalho apropriado.
- O script `logs.py` auxilia na coleta de logs para definir a configuração dos perfis AppArmor, principalmente se estiverem em modo **complain**.

---

## Estrutura de Diretórios

```plaintext
coderunner/
├── accessories
│   ├── libs.yml
│   ├── logs.py
│   └── modos_aa.yml
├── inventories
│   └── hosts
├── roles
│   ├── namehost
│   │   ├── files/
│   │   ├── handlers/main.yml
│   │   ├── meta/main.yml
│   │   └── tasks/main.yml
│   ├── preinstall
│   │   ├── files/
│   │   │   ├── chrony.conf
│   │   │   └── vimrc
│   │   ├── handlers/main.yml
│   │   ├── tasks/
│   │   │   ├── firstSetup.yml
│   │   │   └── main.yml
│   │   ├── templates/
│   │   │   ├── chrony.conf.j2
│   │   │   ├── index.html.j2
│   │   │   └── profile.j2
│   │   └── vars/main.yml
│   ├── jobe
│   │   ├── handlers/main.yml
│   │   ├── tasks/
│   │   │   ├── apikeytasks.yml
│   │   │   └── main.yml
│   │   ├── templates/
│   │   │   ├── Jobe.php.j2
│   │   │   └── key.php.j2
│   │   └── vars/main.yml
│   ├── postinstall
│   │   ├── handlers/main.yml
│   │   └── tasks/main.yml
│   ├── role-zabbix-agent
│   │   ├── defaults/main.yml
│   │   ├── handlers/main.yml
│   │   ├── meta/main.yml
│   │   └── tasks/
│   │       ├── centos7.yml
│   │       ├── debian.yml
│   │       ├── main.yml
│   │       └── rocky.yml
│   └── securing
│       ├── handlers/main.yml
│       ├── tasks/
│       │   ├── apparmor.yml
│       │   ├── main.yml
│       │   └── ufw.yml
│       ├── templates/
│       │   ├── perfil-default.j2
│       │   ├── perfil-sql.j2
│       └── vars/main.yml
├── collections.yml
├── main.yml
└── README.md
```

---

## Versão do Ansible

**Ansible-core 2.16**  
Instale as coleções especificadas no arquivo `collections.yml`:

```bash
ansible-galaxy collection install -r collections.yml
```

---

## Configuração do Arquivo `hosts`

```ini
[jobe]
192.168.1.23 ansible_user=root hostname='jobe' ansible_ssh_private_key_file=/etc/ssh/ssh_keys/id_rsa
```

---

## Execução por Tags

```bash
# Atualizar o nome da máquina e realizar update
ansible-playbook -i inventories/hosts main.yml --tags "rename"

# Instalar pré-requisitos
ansible-playbook -i inventories/hosts main.yml --tags "pre"

# Instalar o Jobe
ansible-playbook -i inventories/hosts main.yml --tags "jobe"

# Verificações pós-instalação
ansible-playbook -i inventories/hosts main.yml --tags "post"

# Instalar o cliente Zabbix
ansible-playbook -i inventories/hosts main.yml --tags "zabbix"

# Configurar firewall e AppArmor
ansible-playbook -i inventories/hosts main.yml --tags "hdr"

# Para pular uma role:
ansible-playbook -i inventories/hosts main.yml --skip-tags "zabbix"
```

---

## Execução Completa

```bash
ansible-playbook -i inventories/hosts main.yml
```

---

## Playbooks `accessories`

```bash
# Rodar o script de configuração de modos
ansible-playbook -i inventories/hosts accessories/modos_aa.yml

# Instalar módulos Python3
ansible-playbook -i inventories/hosts accessories/libs.yml

# Instalar um módulo específico
ansible-playbook -i inventories/hosts accessories/libs.yml --tags "matplotlib"
```

---

## Variáveis

### `preinstall`

- **ntp_server**: Endereço do servidor NTP

### `jobe`

- **jobe_config_path**: Caminho do `Jobe.php` gerado
- **jobe_api_key_path**: Caminho do arquivo de chave da API
- **jobe_api_key_dir**: Diretório remoto da chave
- **jobe_key_rate_limit**: Tempo de rate limit da chave
- **max_users**: Número de execuções simultâneas permitidas

### `securing`

- **allowed_web_ips**: IPs com acesso à porta 80
- **zabbix_server**: IPs dos servidores Zabbix
- **zabbix_port**: Porta de comunicação cliente-servidor Zabbix

---

## Licença

Este projeto é distribuído conforme as diretrizes internas da equipe de infraestrutura.  
Para contribuições ou melhorias, entre em contato com o administrador responsável.
