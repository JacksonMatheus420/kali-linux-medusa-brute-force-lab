# Comandos utilizados no laboratório

Este documento reúne os principais comandos utilizados durante os experimentos de auditoria de segurança.

## 1. Identificação de rede

### Kali Linux

```bash
ip addr
```

Identifica as interfaces de rede e seus endereços IP.

### Metasploitable 2

```bash
ifconfig
```

Exibe informações das interfaces de rede.

### Teste de conectividade

```bash
ping -c 4 IP_DO_METASPLOITABLE
```

Verifica a comunicação entre as máquinas.

## 2. Medusa

### Verificar instalação

```bash
medusa -h
```

Apresenta a ajuda da ferramenta.

### Listar módulos

```bash
medusa -d
```

Apresenta os módulos disponíveis.

### Consultar módulo FTP

```bash
medusa -M ftp -q
```

Exibe informações sobre o módulo FTP.

## 3. Nmap

### Identificar serviço FTP

```bash
nmap -sV -p 21 IP_DO_METASPLOITABLE
```

### Identificar serviços SMB

```bash
nmap -sV -p 139,445 IP_DO_METASPLOITABLE
```

### Identificar informações SMB

```bash
nmap --script smb-os-discovery -p 445 IP_DO_METASPLOITABLE
```

## 4. SMBClient

### Identificar compartilhamentos

```bash
smbclient -L //IP_DO_METASPLOITABLE -N
```

Verifica os compartilhamentos SMB que podem ser listados sem autenticação.

## 5. Wordlists

### Criar diretório

```bash
mkdir -p ~/medusa-lab/wordlists
```

### Criar arquivo de usuários

```bash
nano users.txt
```

### Criar arquivo de senhas

```bash
nano passwords.txt
```

## Observação

Os comandos foram apresentados para fins educacionais e devem ser utilizados exclusivamente em ambientes próprios ou com autorização expressa.
