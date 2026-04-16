# EDAssistant Backend

Backend oficial do **EDAssistant**, responsável por processar o Journal do Elite Dangerous, enviar eventos para a INARA e fornecer dados em tempo real para overlays externos via WebSocket.

Este projeto inclui:

- Servidor backend otimizado  
- Integração com INARA  
- Monitoramento automático do Journal  
- WebSocket para overlays  
- Instalador profissional com desinstalador completo  

---

## 🚀 Instalação

1. Acesse a aba **Releases** no GitHub.  
2. Baixe o arquivo:  
   **EDAssistant_Installer.exe**  
3. Execute o instalador e siga as instruções na tela.

---

## ⚙️ Configuração

Após a primeira execução, o arquivo `config.json` será criado automaticamente.

Edite os seguintes campos:

```json
{
  "inara_api_key": "SUA_CHAVE_AQUI",
  "commander_name": "Seu CMDR",
  "websocket_port": 8080
}
