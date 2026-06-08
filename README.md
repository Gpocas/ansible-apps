# ansible-apps

Playbook Ansible para configurar máquinas Ubuntu via três gerenciadores de pacotes: **apt**, **Homebrew (linuxbrew)** e **uv**.

## Pré-requisitos

```bash
# Opção 1 — via apt (mais simples)
sudo apt update
sudo apt install ansible -y

# Opção 2 — via PPA oficial (versão mais recente)
sudo apt install software-properties-common -y
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible -y
```

- Ansible >= 2.12 instalado na máquina de controle
- Coleção `community.general` instalada:
  ```bash
  ansible-galaxy collection install community.general
  ```
- Acesso SSH com sudo aos hosts alvo

## Configuração dos hosts

Edite `inventory.ini` e adicione os IPs ou hostnames dos servidores Ubuntu:

```ini
[ubuntu]
192.168.1.10
192.168.1.11 ansible_user=deployer ansible_ssh_private_key_file=~/.ssh/id_rsa
```

## Como rodar

### Rodar tudo
```bash
ansible-playbook playbook.yml
```

### Rodar somente uma role
```bash
ansible-playbook playbook.yml --tags apt
ansible-playbook playbook.yml --tags brew
ansible-playbook playbook.yml --tags uv
```

### Dry-run (checar sem aplicar)
```bash
ansible-playbook playbook.yml --check
```

### Rodar para um host específico
```bash
ansible-playbook playbook.yml --limit 192.168.1.10
```

## Como adicionar novos pacotes

### apt — `roles/apt-packages/vars/main.yml`
```yaml
apt_packages:
  - git
  - curl
  - meu-novo-pacote   # <-- adicione aqui
```

### Homebrew — `roles/brew-packages/vars/main.yml`
```yaml
brew_packages:
  - gh
  - eza
  - meu-novo-pacote   # <-- adicione aqui
```

### uv tools — `roles/uv-packages/vars/main.yml`
```yaml
uv_tools:
  - ruff
  - black
  - minha-nova-ferramenta   # <-- adicione aqui
```

## Estrutura do projeto

```
ansible-apps/
├── ansible.cfg               # Configurações padrão (inventory, host key checking)
├── inventory.ini             # Lista de hosts
├── playbook.yml              # Entrada principal — aplica as três roles
└── roles/
    ├── apt-packages/
    │   ├── tasks/main.yml    # Atualiza cache e instala pacotes via módulo apt
    │   └── vars/main.yml     # Lista de pacotes apt
    ├── brew-packages/
    │   ├── tasks/main.yml    # Instala Homebrew se ausente, adiciona ao PATH, instala pacotes
    │   └── vars/main.yml     # Lista de pacotes brew + caminhos de instalação
    └── uv-packages/
        ├── tasks/main.yml    # Instala uv se ausente, instala ferramentas via uv tool install
        └── vars/main.yml     # Lista de ferramentas uv + caminho do binário
```

## Notas

- Todos os tasks são **idempotentes**: rodar o playbook múltiplas vezes é seguro.
- A role `brew-packages` requer `community.general.homebrew`. Se o módulo não estiver disponível, instale a coleção conforme indicado nos pré-requisitos.
- O `uv` é instalado por usuário (`~/.local/bin/uv`). Para instalar globalmente, ajuste o task de instalação para usar `become: true` e mover o binário para `/usr/local/bin`.
