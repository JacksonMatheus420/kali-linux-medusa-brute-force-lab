## Resultados da enumeração SMB

### Verificação das portas

Foi realizada uma análise das portas TCP 139 e 445 utilizando Nmap.

### Identificação do sistema

Foi utilizado o script smb-os-discovery para coletar informações sobre o serviço SMB.

### Verificação de compartilhamentos

Foi utilizado o SMBClient para verificar os compartilhamentos disponíveis no ambiente de laboratório.

### Análise de segurança

A enumeração SMB permite identificar informações que podem auxiliar na avaliação da superfície de exposição de um sistema.

O Password Spraying representa um risco quando existem contas com senhas previsíveis ou mecanismos insuficientes de proteção contra tentativas automatizadas.

### Recomendações

- Utilizar senhas fortes e exclusivas.
- Implementar monitoramento de autenticação.
- Restringir acessos aos compartilhamentos.
- Detectar tentativas distribuídas entre diferentes contas.
- Aplicar políticas de bloqueio e autenticação multifator.

### Resultado

Os resultados específicos serão registrados após a execução dos comandos.

### Status

Em desenvolvimento.
