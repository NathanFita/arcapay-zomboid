# ArcaPay - Project Zomboid

Integração do ArcaPay com servidores Project Zomboid via RCON.

## Script RCON Universal

Este jogo usa o script **RCON Universal** do ArcaPay:
**https://github.com/NathanFita/arcapay-rcon**

## Configuração

No painel do ArcaPay, configure a conexão RCON do seu servidor Project Zomboid:

| Campo    | Valor                                      |
| -------- | ------------------------------------------ |
| Host     | IP do seu servidor Project Zomboid         |
| Porta    | Definida no `servertest.ini`               |
| Senha    | Definida no `servertest.ini`               |

No arquivo `servertest.ini` do servidor:

```ini
RCONPort=27015
RCONPassword=minha_senha_rcon
```

## Comandos Exemplo

```
adduser <username> <password>
grantadmin <username>
removeadmin <username>
kickuser <username>
banuser <username>
servermsg Mensagem para todos
setaccesslevel <username> <level>
save
quit
```

## Links

- **ArcaPay**: https://arcapay.org
- **Discord**: https://discord.gg/atlanta
