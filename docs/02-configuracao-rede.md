# 02 — Configuração de Rede

## Objetivo

Configurar a comunicação entre as máquinas virtuais Kali Linux e Metasploitable 2 utilizando a rede Host-Only do VirtualBox.

## Configuração

O ambiente utiliza uma rede Host-Only para permitir a comunicação entre as máquinas virtuais em um ambiente isolado.

### Máquina atacante
- Sistema operacional: Kali Linux.
- Função: executar ferramentas de auditoria.
- Ferramenta principal: Medusa.

### Máquina de destino
- Sistema operacional: Metasploitable 2.
- Função: ambiente vulnerável para testes controlados.

## Comandos utilizados

Para identificar o endereço IP no Kali Linux:

```bash
ip addr
```

Para identificar o endereço IP no Metasploitable 2:

```bash
ifconfig
```

Para testar a conectividade:

```bash
ping -c 4 ENDERECO_IP
```

## Resultado

Os resultados dos testes de conectividade serão registrados após a execução.

## Observação

As capturas de tela foram dispensadas nesta documentação. Os procedimentos e resultados serão apresentados por meio de registros textuais.

## Status

Em desenvolvimento.
