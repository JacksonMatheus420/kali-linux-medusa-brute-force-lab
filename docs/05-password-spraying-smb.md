# 05 — Auditoria SMB e Password Spraying

## Objetivo

Compreender o funcionamento do protocolo SMB, identificar possíveis configurações inseguras e estudar o conceito de Password Spraying em um ambiente controlado.

## Ferramentas utilizadas

- Kali Linux
- Nmap
- SMBClient
- Medusa
- Metasploitable 2

## Sobre o protocolo SMB

O Server Message Block (SMB) é um protocolo de comunicação utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes.

As portas mais comuns são:

- TCP 139
- TCP 445

## Identificação do serviço

Comando utilizado:

```bash
nmap -sV -p 139,445 IP_DO_METASPLOITABLE
```

## Identificação do sistema

```bash
nmap --script smb-os-discovery -p 445 IP_DO_METASPLOITABLE
```

## Identificação de compartilhamentos

```bash
smbclient -L //IP_DO_METASPLOITABLE -N
```

## O que é Password Spraying?

Password Spraying é uma técnica de tentativa de autenticação que utiliza uma senha comum contra diferentes contas de usuários.

Diferentemente da força bruta tradicional, que testa diversas senhas para uma conta, essa técnica distribui as tentativas entre diferentes usuários.

## Riscos identificados

- Utilização de senhas previsíveis.
- Contas com credenciais padrão.
- Compartilhamentos sem restrições adequadas.
- Ausência de monitoramento de autenticação.
- Configurações inseguras de SMB.

## Medidas de mitigação

- Implementar políticas de senhas fortes.
- Utilizar autenticação multifator quando disponível.
- Monitorar tentativas de autenticação.
- Restringir acessos aos compartilhamentos.
- Desabilitar SMBv1 quando não for necessário.
- Implementar políticas de bloqueio e detecção de tentativas suspeitas.

## Resultados

Os resultados serão registrados após a execução dos testes.

## Status

Em desenvolvimento.
