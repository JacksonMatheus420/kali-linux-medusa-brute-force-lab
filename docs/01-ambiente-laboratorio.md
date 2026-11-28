# 01 — Configuração do Ambiente

## Objetivo

Documentar a preparação do laboratório de testes de segurança utilizando máquinas virtuais.

## Ambiente utilizado

| Componente | Descrição |
|---|---|
| Máquina atacante | Kali Linux |
| Máquina de destino | Metasploitable 2 |
| Virtualizador | Oracle VirtualBox |
| Rede | Host-Only |
| Ferramenta principal | Medusa |

## Arquitetura

O laboratório utiliza duas máquinas virtuais conectadas por uma rede Host-Only.

O Kali Linux será utilizado para executar os testes de auditoria, enquanto o Metasploitable 2 funcionará como ambiente vulnerável.

## Segurança

Os testes serão realizados exclusivamente em ambiente virtual controlado, sem atingir sistemas de terceiros.

## Evidências

As capturas de tela da configuração do ambiente serão adicionadas à pasta `images/ambiente/`.

## Status

Em desenvolvimento.
