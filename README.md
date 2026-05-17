# emporio-gestao-equipamentos
# Emporio Gerenciamento
Sistema de gerenciamento de equipamentos com interface web para controle, monitoramento e gestão de inventário de ativos.
## Funcionalidades
- **Cadastro de Equipamentos**: Adicione equipamentos com nome, IP, usuário e senha
- **Monitoramento em Tempo Real**: Verificação de status online/offline via ping
- **Controle Remoto**: Execute comandos de shutdown e reboot via SSH
- **Terminal SSH**: Acesso direto ao terminal dos equipamentos via WebSocket
- **API REST**: Interface de programação para integrações
## Tecnologias
- Electron (desktop)
- Express.js (backend)
- Node.js
- WebSocket (terminal)
- SSH2 (conexões remotas)
## Como Executar
```bash
npm install
npm start
```
O servidor estará disponível em `http://localhost:3001`
## Variáveis de Ambiente
Crie um arquivo `.env` na raiz do projeto se necessário:
```
PORT=3001
```
## Estrutura
```
├── server.js       # Servidor principal e API
├── index.html      # Interface web
├── data/           # Dados dos equipamentos
├── icons/          # Ícones da aplicação
└── package.json    # Dependências
```
## Licença
MIT
