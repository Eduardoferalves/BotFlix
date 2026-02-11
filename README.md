# 🎬 BotFlix

**Seu assistente pessoal para encontrar o filme perfeito**

Um site inteligente que usa IA para recomendar filmes baseado no seu estado emocional ou preferência de gênero. Simplesmente diga como você está se sentindo e receba uma recomendação de filme perfeita!

![BotFlix Preview](src/images/botflix-robot.jpg)

## ✨ Sobre o Projeto

BotFlix é um aplicativo inovador que combina inteligência artificial com dados reais de filmes para oferecer recomendações personalizadas. Ao invés de navegar por listas intermináveis de filmes, você pode simplesmente expressar seu estado emocional ou o tipo de filme que procura, e deixar a IA trabalhar para você.

### Exemplo de Uso:
- **Usuário diz:** "Estou triste e preciso de algo engraçado para animar"
- **BotFlix retorna:** Uma comédia recente bem avaliada com capa e informações completas

## 🚀 Como Funciona

O BotFlix utiliza uma arquitetura moderna e integrada:

```
┌─────────────────────────────────────────────────────────┐
│                      USUÁRIO                              │
│             (Digita sua preferência)                      │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
          ┌─────────────────────┐
          │   Aplicação Web     │
          │   (HTML/CSS/JS)     │
          └────────┬────────────┘
                   │
          Envia via WEBHOOK
                   │
                   ▼
        ┌──────────────────────┐
        │   Workflow N8N       │
        │   (Orquestração)     │
        └────────┬─────────────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
   ┌─────────────┐  ┌──────────────┐
   │ AI Agent    │  │ Google       │
   │ (Extrai     │◄─┤ Gemini Chat  │
   │  o título)  │  │ Model        │
   └────┬────────┘  └──────────────┘
        │
        │ (Título do filme)
        ▼
   ┌──────────────────────┐
   │ TheMovieDB API       │
   │ (Busca informações   │
   │  e capa do filme)    │
   └────────┬─────────────┘
            │
            ▼
   ┌──────────────────────┐
   │ Dados do Filme:      │
   │ - Título             │
   │ - Capa               │
   │ - Sinopse            │
   │ - Avaliação          │
   └──────────────────────┘
```

## 🛠️ Tecnologias Utilizadas

### **Frontend**
- **HTML5** - Estrutura semântica e responsiva
- **CSS3** - Design moderno com animações suaves
- **JavaScript** - Lógica de frontend e integração com APIs

### **Backend & IA**
- **N8N** - Plataforma de orquestração e automação de workflows
- **Google Gemini Chat Model** - IA generativa para análise de preferências do usuário
- **TheMovieDB API** - Banco de dados real de filmes com capas e informações

### **Estilo & Design**
- **Google Fonts (Inter)** - Tipografia limpa e profissional
- **Animações CSS** - Efeitos visuais fluidos
- **Design Responsivo** - Funciona em desktop, tablet e mobile

## 📁 Estrutura do Projeto

```
botflix/
├── index.html                 # Página principal da aplicação
├── README.md                  # Este arquivo
├── My workflow.json           # Configuração do workflow N8N
└── src/
    ├── css/
    │   ├── reset.css         # Estilos de reset/normalização
    │   └── styles.css        # Estilos principais da aplicação
    ├── images/
    │   └── botflix-robot.jpg # Logo/mascote do assistente
    └── js/
        └── index.js          # Lógica JavaScript principal
```

## 🎯 Funcionalidades

✅ **Recomendação Inteligente** - IA que entende contexto emocional e preferências  
✅ **Interface Intuitiva** - Design moderno e fácil de usar  
✅ **Informações Completas** - Título, capa, sinopse e avaliação do filme  
✅ **Dados Reais** - Integrado com banco de dados do TheMovieDB  
✅ **Design Responsivo** - Funciona em qualquer dispositivo  
✅ **Animações Suaves** - Experiência visual agradável  
✅ **Busca não-invasiva** - Sem filmes fictícios, apenas reais e populares  

## 📱 Como Usar

### 1. **Abra a Aplicação**
Abra o arquivo `index.html` em seu navegador.

### 2. **Digite sua Preferência**
Na caixa de texto, digite como você está se sentindo ou que tipo de filme deseja:

Exemplos válidos:
- "Quero algo engraçado para relaxar depois do trabalho"
- "Estou procurando um thriller que me deixe na ponta da cadeira"
- "Algo romântico para assistir com minha namorada"
- "Uma ficção científica épica e futurista"

### 3. **Busque a Recomendação**
Clique no botão "Encontrar Filmes Perfeitos" ou pressione `Enter` na caixa de texto.

### 4. **Veja o Resultado**
A aplicação retornará um filme recomendado com:
- Capa oficial do filme
- Título completo
- Sinopse detalhada
- Avaliação (nota de 1 a 10)

## ⚙️ Configuração

### **Pré-requisitos**
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Conexão com internet (para acessar as APIs)
- Conta/instância N8N ativa com workflow configurado

### **Variáveis de Ambiente**

O webhook do N8N está configurado em `src/js/index.js`:

```javascript
const webhookUrl = "https://eduardoferalves.app.n8n.cloud/webhook/botflix";
```

Para usar em sua própria instância, altere a URL para a sua:

```javascript
const webhookUrl = "SEU_WEBHOOK_URL_AQUI";
```

### **Credentials Necessários**

O workflow N8N requer:

1. **Google Gemini API** - Para análise inteligente das preferências
   - Obtenha em: https://makersuite.google.com/app/apikey

2. **TheMovieDB API** - Para buscar filmes e capas
   - Obtenha em: https://www.themoviedb.org/settings/api

3. **N8N Webhook** - Para comunicação entre frontend e IA
   - Configure em sua instância N8N

## 🔄 Fluxo de Funcionamento do Workflow N8N

### Etapas do Processo:

1. **Webhook** - Recebe a solicitação do usuário do frontend
2. **AI Agent** - Processa a preferência com Google Gemini
   - Extrai o título do filme em JSON
   - Segue instruções estritas para retornar apenas filmes reais
3. **HTTP Request** - Busca o filme na API TheMovieDB
   - Query parametrizado com o título extraído
4. **Respond to Webhook** - Retorna os dados completos ao frontend

### Regras de IA Configuradas:

- ✅ Apenas filmes reais e que existem de verdade
- ✅ Prioriza títulos populares e bem avaliados
- ✅ Retorna um filme por vez
- ✅ Formato JSON estruturado
- ❌ Sem filmes inventados
- ❌ Sem explicações ou comentários adicionais

## 🎨 Design & UX

### **Paleta de Cores**
- **Primária:** #E50914 (Vermelho Netflix)
- **Fundo:** #000000 (Preto profundo)
- **Texto:** #FFFFFF (Branco)
- **Acentos:** #F40612, #D0D0D0

### **Animações**
- **Float:** Mascote flutuante infinitamente
- **Slide:** Fundo gradiente animado
- **Hover:** Cards de filme elevan e escalam

### **Tipografia**
- **Font:** Inter (Google Fonts)
- **Pesos:** 300, 400, 500, 600, 700
- **Responsivo:** Adapta-se a todos os tamanhos de tela

## 🌐 APIs Utilizadas

### **TheMovieDB API**
```
Endpoint: https://api.themoviedb.org/3/search/movie
Method: GET
Parâmetro: query (título do filme)
Autenticação: Bearer Token

Dados Retornados:
- title: Título do filme
- poster_path: URL da capa
- overview: Sinopse
- vote_average: Avaliação (1-10)
- release_date: Data de lançamento
```

### **Google Gemini Chat Model**
```
Função: Análise inteligente de preferências
Entrada: Descrição do estado/preferência do usuário
Saída: Título do filme em formato JSON
```

## 🚨 Troubleshooting

### **"Preencha o campo de humor!"**
- A caixa de texto está vazia
- Digite sua preferência de filme/estado emocional

### **Nenhum filme retornado**
- O Firebase/N8N pode estar offline
- Verifique sua conexão com internet
- Confirme que o webhook está ativo

### **Capa do filme não aparece**
- TheMovieDB API pode estar indisponível
- Ou o filme não tem capa registrada no banco de dados

### **Erro de CORS**
- O webhook N8N pode ter restrições de origem
- Configure a política de CORS adequadamente

## 📚 Recursos Adicionais

- [Documentação N8N](https://docs.n8n.io/)
- [Documentação Google Gemini API](https://ai.google.dev/)
- [Documentação TheMovieDB API](https://developer.themoviedb.org/)
- [MDN Web Docs](https://developer.mozilla.org/)

## 💡 Ideias para Melhorias Futuras

- [ ] Salvar histórico de recomendações
- [ ] Múltiplas recomendações por busca
- [ ] Filtro por gênero/ano específico
- [ ] Integração com plataformas de streaming
- [ ] Sistema de favoritos
- [ ] Compartilhamento de recomendações
- [ ] Modo escuro/claro
- [ ] Suporte a múltiplos idiomas
- [ ] Integração com Letterboxd ou IMDb
- [ ] Análise de sentimento avançada

## 📝 Licença

Este projeto é de uso pessoal. Sinta-se livre para adaptá-lo conforme suas necessidades.

## 👤 Créditos

- **Conceito e Desenvolvimento:** Seu Nome Aqui
- **IA:** Google Gemini
- **Banco de Dados de Filmes:** TheMovieDB
- **Orquestração:** N8N
- **Design Inspirado em:** Netflix

---

**Feito com ❤️ por Dudu** - Encontre seu filme perfeito! 🎬
