## Teste de autenticação com Medusa

Foi realizado um teste controlado de autenticação utilizando a ferramenta Medusa e o módulo FTP.

### Comando utilizado

```bash
medusa -h IP_DO_METASPLOITABLE -u msfadmin -p msfadmin -M ftp -t 1 -v 6
```

### Credenciais utilizadas

- Usuário: msfadmin
- Senha: msfadmin

### Análise

O experimento permite verificar como credenciais padrão e previsíveis podem representar riscos à segurança de serviços FTP.

### Resultado

Aguardar o registro do resultado obtido durante a execução.

### Conclusão

A utilização de credenciais padrão representa uma falha de segurança que pode facilitar acessos não autorizados.

É fundamental substituir credenciais padrão durante a configuração inicial de qualquer sistema.
