# MonitorCSI - Dashboard de Análise de Notícias

Um dashboard para monitorar e analisar notícias relacionadas à sua instituição em tempo real.

## 📋 Funcionalidades

- ✅ Coleta automática de notícias de múltiplas fontes
- ✅ Dashboard visual com análise de tendências
- ✅ Classificação por categoria e sentimento
- ✅ Busca e filtros avançados
- ✅ Alertas em tempo real
- ✅ Relatórios e estatísticas

## 🏗️ Arquitetura

```
monitorcsi/
├── frontend/          # Aplicação web do dashboard
├── backend/           # API e lógica de processamento
├── scraper/           # Coleta de notícias
├── database/          # Configurações de banco de dados
└── docs/              # Documentação
```

## 🚀 Começar

### Pré-requisitos
- Node.js 18+ ou Python 3.9+
- Docker (opcional)
- Git

### Instalação

```bash
# Clone o repositório
git clone https://github.com/dcontrampgo-rgb/monitorcsi.git
cd monitorcsi

# Configurar ambiente
cp .env.example .env

# Instalar dependências
npm install  # ou pip install -r requirements.txt

# Iniciar desenvolvimento
npm run dev
```

## 📚 Documentação

- [Setup de Desenvolvimento](docs/SETUP.md)
- [Arquitetura](docs/ARCHITECTURE.md)
- [API Reference](docs/API.md)

## 📄 Licença

MIT

## 👤 Autor

[dcontrampgo-rgb](https://github.com/dcontrampgo-rgb)
