# Kali Linux + Medusa | Laboratório de Auditoria de Segurança

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-Security-blue?logo=kalilinux)
![Medusa](https://img.shields.io/badge/Tool-Medusa-red)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Virtualization-blue?logo=virtualbox)
![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-yellow)

## Sobre o projeto

Este projeto tem como objetivo desenvolver um laboratório prático de Segurança da Informação utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA.

O laboratório foi desenvolvido para estudar e simular ataques de força bruta e Password Spraying em ambientes controlados, permitindo compreender como vulnerabilidades relacionadas à autenticação podem comprometer a segurança de sistemas.

Além da execução dos testes, serão documentadas as técnicas utilizadas, os resultados obtidos e as principais medidas de prevenção.

## Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Conhecer e utilizar a ferramenta Medusa.
- Simular ataques contra serviços FTP.
- Realizar testes de autenticação em aplicações web utilizando DVWA.
- Compreender o funcionamento do Password Spraying em SMB.
- Identificar vulnerabilidades relacionadas ao gerenciamento de senhas.
- Conhecer técnicas de mitigação e proteção contra ataques de autenticação.

## Tecnologias e ferramentas

| Ferramenta | Utilização |
|---|---|
| Kali Linux | Sistema operacional para auditoria de segurança |
| Medusa | Auditoria automatizada de autenticação |
| Metasploitable 2 | Máquina virtual vulnerável |
| DVWA | Aplicação web vulnerável para estudos |
| VirtualBox | Virtualização dos ambientes |
| GitHub | Versionamento e documentação do projeto |

## Arquitetura do laboratório

O ambiente é composto por duas máquinas virtuais:

**Máquina 1 — Kali Linux**
- Sistema utilizado para executar os testes.
- Ferramenta Medusa instalada.
- Ferramentas auxiliares para análise de rede.

**Máquina 2 — Metasploitable 2**
- Sistema vulnerável utilizado como alvo.
- Serviços FTP e SMB para experimentação.
- Ambiente destinado exclusivamente a testes de segurança.

A comunicação entre as máquinas ocorre por meio de uma rede Host-Only no VirtualBox, mantendo os testes isolados da rede externa.

## Cenários de testes

### 1. Força bruta em FTP

Objetivo: compreender como ataques automatizados podem explorar credenciais fracas em serviços FTP.

Atividades:
- Identificação do serviço FTP.
- Criação de wordlists de usuários e senhas fictícias.
- Execução de testes controlados utilizando Medusa.
- Análise dos resultados.

Status: Em desenvolvimento.

### 2. Testes de autenticação Web — DVWA

Objetivo: estudar vulnerabilidades de autenticação em aplicações web.

Atividades:
- Configuração do ambiente DVWA.
- Identificação do formulário de autenticação.
- Automação de tentativas controladas.
- Análise dos mecanismos de proteção.

Status: Em desenvolvimento.

### 3. Password Spraying — SMB

Objetivo: compreender como o Password Spraying utiliza uma mesma senha em diferentes contas de usuários.

Atividades:
- Identificação do serviço SMB.
- Enumeração de usuários no ambiente de laboratório.
- Criação de listas de usuários fictícios.
- Execução de testes controlados.
- Análise dos resultados.

Status: Em desenvolvimento.

## Medidas de mitigação

Durante os experimentos serão estudadas as seguintes medidas preventivas:

- Utilização de senhas fortes e exclusivas.
- Implementação de políticas de bloqueio de contas.
- Autenticação multifator (MFA).
- Monitoramento de tentativas de autenticação.
- Limitação de tentativas de login.
- Desativação de serviços desnecessários.
- Utilização de protocolos seguros.
- Implementação de mecanismos de detecção de atividades suspeitas.

## Estrutura do repositório

```text
docs/       Documentação dos experimentos
wordlists/  Listas utilizadas nos testes
commands/   Comandos executados
images/     Evidências e capturas de tela
results/    Resultados dos experimentos
```

## Considerações finais

Este projeto faz parte do meu processo de aprendizado em Segurança da Informação e Cibersegurança.

Através da construção deste laboratório, busco desenvolver conhecimentos práticos sobre auditoria de autenticação, identificação de vulnerabilidades e implementação de medidas preventivas.

O objetivo não é apenas compreender como os ataques acontecem, mas também aprender como identificar, prevenir e responder a essas ameaças.

## Aviso legal

Todos os testes apresentados neste projeto são realizados exclusivamente em ambiente virtual controlado, utilizando máquinas vulneráveis destinadas à aprendizagem.

Não devem ser executados testes de força bruta ou tentativas de autenticação contra sistemas de terceiros sem autorização expressa.

---

**Projeto desenvolvido para fins educacionais e de estudo em Segurança da Informação.**
