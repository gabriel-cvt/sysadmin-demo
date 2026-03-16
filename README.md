# Administração de sistemas: SSH + Fail2Ban com Docker

Este projeto simula um ambiente de rede real para estudo de automatização de segurança para um sysadmin. O objetivo é observar como o **Fail2Ban** protege um servidor contra ataques de força bruta, manipulando regras de firewall em tempo real.

## Arquitetura

O ambiente é orquestrado via Docker Compose em uma rede isolada:

| Serviço     | Função         | Ferramentas                          |
| :---------- | :------------- | :----------------------------------- |
| **Server**  | Alvo Protegido | OpenSSH, Fail2Ban, Iptables, Rsyslog |
| **Client1** | Atacante A     | OpenSSH Client, Hydra, Wordlist      |
| **Client2** | Atacante B     | OpenSSH Client, Hydra, Wordlist      |

---

## Como Iniciar

1. **Suba os containers:**
   ```bash
   docker-compose up -d --build
   ```
2. Acesse o terminal do Servidor:
   ```bash
   docker exec -it server bash
   ```
3. Acesse o terminal de um cliente:
   ```bash
   docker exec -it client1 bash
   ```

## Configurações de Defesa

- **maxretry = 3**: O IP é banido após 3 tentativas falhas.
- **findtime = 1m**: As falhas devem ocorrer dentro de 1 minuto para contar.
- **bantime = 5m**: O banimento dura 5 minutos.
- **mode = aggressive**: Busca por padrões mais detalhados de erro nos logs.

## Operações e Monitoramento no Servidor

1. Auditoria e logs em tempo real

```bash
tail -f /var/log/fail2ban.log
```

2. Verificar status do Fail2Ban no serviço ssh

```bash
fail2ban-client status sshd
```

3. Verificar regras no firewall (iptables)

```bash
iptables -L -n -v
```

4. Remover um banimento manualmente

```bash
# fail2ban-client set <chain> unbanip <ip>
fail2ban-client set sshd unbanip 172.19.0.3
```

## Simulação de ataque via ssh (Client)

Para testar a defesa contra força bruta, utilizamos Hydra dentro do container do cliente, com objetivo de descobrir a senha do usuário

```bash
hydra -l demo -P /senhas.txt server ssh
```

> Também é possível atacar manualmente a partir do ssh, tentando repetidas vezes (até ser banido) uma senha.
