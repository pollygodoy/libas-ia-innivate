# Tecnologia, Inteligência Artificial e Libras

Descrição:

- Projeto voltado ao ODS 9 (Indústria, Inovação e Infraestrutura) com objetivo de promover acessibilidade em Campinas/SP. O foco é simplificar termos técnicos para que possam ser sinalizados em Libras.

Teste (prompt de inclusão):

"Explique o que é uma 'API' de forma simples para que eu possa sinalizar em Libras para um aluno iniciante em tecnologia."

Tecnologias:

- Java (Spring Boot)
- React.js
- API do Gemini (ou outro provedor de LLM)
- Lucide-React (ícones)

Como rodar (desenvolvimento):

1. Instalar dependências:

```
npm install
```

2. Rodar o projeto:

```
npm start
```

Segurança da chave:

- Nunca coloque sua chave real diretamente no código.
- Use um arquivo `.env` local com as variáveis `REACT_APP_API_KEY` e `REACT_APP_TEST_PROMPT`.
- Adicione `.env` ao `.gitignore` (já presente neste repositório).

Estrutura sugerida do projeto (VS Code):

```
libras-ia-innovate/
├── public/              # Arquivos estáticos (ícones, imagens)
├── src/
│   ├── components/      # (Opcional) Se quiser separar o Chat em outro arquivo
│   ├── App.js           # O código React
│   ├── App.css          # Estilização adicional (ou use Tailwind como preferir)
│   └── index.js         # Ponto de entrada do React
├── .gitignore           # Para não subir a pasta node_modules e .env
├── package.json         # Dependências do projeto (React, Lucide-React)
└── README.md            # Documentação do projeto (Essencial)
```

Próximos passos recomendados:

- Preparar o backend Spring Boot para receber requisições e encaminhar para a API da IA com segurança (proxy + server-side key).
- Implementar componentes de interface para conversão de texto para Libras (roteiro de sinais) e fluxo de revisão com instrutor.
- Gravar um vídeo demo de ~5 minutos mostrando o fluxo (entrada, explicação simplificada, sinalização em Libras).
# Tecnologia, Inteligência Artificial e Libras

Projeto voltado ao ODS 09, promovendo acessibilidade tecnológica em Campinas/SP.

## Descrição
Este repositório demonstra uma interface React para facilitar a comunicação de conceitos técnicos em Libras. O foco é simplificar termos técnicos para que possam ser sinalizados a estudantes iniciantes em tecnologia.

## Prompt de teste (frase inicial)
Explique o que é uma 'API' de forma simples para que eu possa sinalizar em Libras para um aluno iniciante em tecnologia.

## Tecnologias
- Java (backend opcional)
- Spring Boot (backend opcional)
- React.js (frontend)
- API do Gemini (ou outra API de LLM)
- lucide-react (ícones)

## Como rodar
1. Instale dependências:

```bash
npm install
```

2. Rode a aplicação:

```bash
npm start
```

> Observação: não coloque chaves reais no código. Use um arquivo `.env` e adicione-o ao `.gitignore`.

## Estrutura de pastas

libras-ia-innovate/
├── public/              # Arquivos estáticos (ícones, imagens)
├── src/
│   ├── components/      # (Opcional)
│   ├── App.js           # Código React principal
│   ├── App.css          # Estilos
│   └── index.js         # Ponto de entrada do React
├── .gitignore
├── package.json
└── README.md

## Segurança da chave
Nunca versionar chaves. Use `.env` com variáveis como `REACT_APP_API_KEY` e mantenha `.env` no `.gitignore`.

## Próximos passos
- Preparar o backend em Spring Boot para rotear requisições à API de LLM (opcional).
- Criar um vídeo de demonstração (~5 minutos) mostrando fluxo: pergunta → simplificação → tradução para Libras.

Se quiser, eu posso estruturar um roteiro para o vídeo ou detalhar o README com instruções de deploy e testes.
