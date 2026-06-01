# Guia de Implementação Distribuída: LibreChat

Este guia descreve os passos para inicializar e validar a infraestrutura distribuída composta pelo **Nó de Aplicação** e **Nó de Dados**.

---

## 1. Preparação do Nó de Dados (Database Host)

1. Navegue até o diretório do banco de dados.
2. Inicie os serviços:
   ```bash
   docker compose up -d
   ```
3. Verifique se o MongoDB está ouvindo na porta padrão:
   ```bash
   netstat -tuln | grep 27017
   ```
4. **Configuração de Firewall (UFW - Exemplo):**
   Permita tráfego apenas do IP do Nó de Aplicação:
   ```bash
   sudo ufw allow from <IP_DO_NO_DE_APLICACAO> to any port 27017
   ```

---

## 2. Preparação do Nó de Aplicação (Application Host)

1. Configure o arquivo `.env` com o IP correto do Nó de Dados na variável `DB_HOST_IP`.
2. Inicie a aplicação:
   ```bash
   docker compose up -d
   ```

---

## 3. Diagnóstico de Conexão

Para garantir que a aplicação consegue alcançar o banco de dados externo:

### Teste de Handshake (No Nó de Aplicação)
Execute um ping ou utilize o `nc` (netcat) para validar a porta:
```bash
docker exec -it LibreChat-API ping database-host
# ou
docker exec -it LibreChat-API nc -zv database-host 27017
```

### Verificação de Logs
Verifique se há erros de conexão na inicialização:
```bash
docker compose logs api | grep -i "mongo"
```

---

## 4. Acesso às Interfaces

- **LibreChat UI:** `http://<IP_DO_NO_DE_APLICACAO>:3080`
- **Mongo Express:** `http://<IP_DO_NO_DE_DADOS>:8081` (Usuário: `admin` / Senha: `pass`)
