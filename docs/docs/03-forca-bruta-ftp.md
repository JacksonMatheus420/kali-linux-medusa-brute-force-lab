# 03 — Auditoria de Autenticação FTP

## Objetivo

Estudar o funcionamento de ataques de força bruta contra serviços FTP em um ambiente virtual controlado.

## Ferramentas utilizadas

- Kali Linux
- Nmap
- Medusa
- Metasploitable 2

## Identificação do serviço

Foi utilizado o Nmap para verificar a disponibilidade do serviço FTP na porta 21.

Comando:

```bash
nmap -sV -p 21 IP_DO_METASPLOITABLE
```

## Preparação das wordlists

Foram criadas listas fictícias de usuários e senhas para fins educacionais.

Arquivos:
- users.txt
- passwords.txt

## Análise de segurança

Serviços FTP podem apresentar riscos quando utilizam credenciais fracas ou permitem autenticação sem mecanismos adequados de proteção.

Uma das principais preocupações é a transmissão de credenciais sem criptografia no FTP tradicional.

## Recomendações de segurança

- Substituir FTP tradicional por SFTP ou FTPS, conforme a necessidade.
- Utilizar senhas fortes.
- Restringir tentativas de autenticação.
- Monitorar tentativas de acesso.
- Desativar serviços desnecessários.

## Resultado

Os resultados da identificação do serviço serão registrados após a execução.

## Status

Em desenvolvimento.
